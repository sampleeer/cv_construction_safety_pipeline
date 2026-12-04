# HelmetWatch

<img width="450" height="682" alt="image" src="https://github.com/user-attachments/assets/8cb899b9-6f19-44a8-8ff5-bf7badc33971" />


детектим каски на стройке. есть каска — ок, нет каски — нарушение. работает на фото и на видео с камеры.
нарушения пишутся в sqlite со снимком, камерой, временем и версией модели. в браузере можно посмотреть детекции на фото и журнал событий.

## как устроено 

Construction-PPE → готовим 3 класса → дообучаем YOLO11n → eval на test → экспорт в ONNX (+ parity + manifest) → видео через OpenCV → очередь последнего кадра → HTTP /inspect → ONNX Runtime → IoU-треки → подтверждение → sqlite + снимок → веб /events /metrics

## когда считаем что нарушение

нарушение = **3 подряд детекции `no_helmet` и минимум секунда**. одна плохая детекция или вообще нет каски в объектах — не событие.
закрываем событие после 2 детекций каски, потери трека или конца потока, причину пишем отдельно. трекер по IoU на областях головы, личности не распознаёт.
подробнее в docs/helmet-design.md

## API 

- `POST /detect` — jpeg/png → боксы, классы, уверенность, время инференса
- `POST /inspect?camera_id=site-1&frame_id=0` — детекции + треки + переходы событий
- `POST /cameras/site-1/end` — закрыть сессию камеры и её события
- `GET /events?camera_id=site-1&limit=50&offset=0` — журнал
- `GET /events/{id}/snapshot` — снимок нарушения
- `GET /model` — классы, версия, provenance, качество, статус
- `GET /health`, `/ready` — liveness и проверка модели
- `GET /metrics` — запросы, задержка, число нарушений

картинки до 8 MiB / 12 МП. одновременно максимум 2 запроса, дальше 429. на камеру нужен растущий frame_id, повтор кадра → 409. новый запуск клиента — закрой старую сессию или дай новый ID. сервер запускать **с одним worker**, треки в памяти.

## CI/CD

PR гоняет проверки питона, правил событий, sqlite, преобразования данных, onnx и api — без скачивания датасета. push/manual — обучение демо, оценка, экспорт, benchmark, контейнерные smoke-тесты. tagged release публикует образ только для `qualified` модели. DVC remote настраивается отдельно; без remote данные качаются, модель переобучается. примеры jenkins в `ci/` и `cd/`.

## про модель

демо-профиль — **experimental**. обучен на части публичного датасета, это не гарантия качества на твоей стройке. результаты твоего запуска будут в `reports/helmet-quality.json`. старый эксперимент и проверки — в docs/verification.md.
метрики на фото ≠ оценка событий на реальном видео.

данные: Construction-PPE / AGPL-3.0. веса: Ultralytics YOLO11. датасет и веса в git не лежат, загрузчик и fingerprints восстановят окружение.

## запуск

нужно: python 3.11/3.12 + git, интернет (зависимости, датасет, веса), docker с compose v2 если в контейнере. команды для linux/macos, из корня проекта. веса/датасет/venv в репо нет — первый запуск готовим руками.

**1) скачать**


```bash

#  скачать проект
git clone https://github.com/sampleeer/cv_construction_safety_pipeline.git
cd cv_construction_safety_pipeline

# окружение и зависимости
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements-export.txt

#  данные + обучение 
python scripts/download_model.py
python -m src.helmet.download
cp configs/helmet-demo.yaml params.yaml
dvc repro

# запуск API - этот процесс оставить висеть, Ctrl+C чтобы сто
uvicorn src.api.main:app --host 127.0.0.1 --port 8000
