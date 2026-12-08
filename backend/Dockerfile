# Создать образ на основе базового слоя,
# который содержит файлы ОС и интерпретатор Python 3.12
FROM python:3.12

# Перейти в образе в директорию /app: в ней будем хранить код проекта.
WORKDIR /app

# Установить gunicorn
RUN pip install gunicorn==25.1.0

# Скопировать с локального компьютера файл зависимостей
# в текущую директорию (в /app)
COPY requirements.txt .

# Выполнить установку зависимостей
RUN pip install -r requirements.txt --no-cache-dir

# Скопировать всё содержимое папки backend
# в текущую рабочую директорию образа — /app
COPY . .

# При старте контейнера запустить gunicorn
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "kittygram_backend.wsgi"]