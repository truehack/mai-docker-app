# mai-docker-app
```
Стек технологий

Python 3.11

FastAPI

Uvicorn

Jinja2

Docker
```

```
Dockerfile

Для сборки образа используется базовый образ python:3.11-slim.
Зависимости устанавливаются через requirements.txt.
Размер итогового образа оптимизирован и не превышает 500 MB.

Команда запуска контейнера указана в формате JSON (CMD).


Сборка Docker-образа
docker build -t mai-docker-app .

Запуск контейнера
docker run -p 8000:8000 mai-docker-app
После запуска приложение доступно по адресу: http://localhost:8000



Запуск с bind mount (режим разработки)

Для удобства разработки можно запустить контейнер с bind mount, чтобы изменения кода применялись без пересборки образа:
docker run -p 8000:8000 \
  -v $(pwd)/app:/app/app \
  mai-docker-app
```
