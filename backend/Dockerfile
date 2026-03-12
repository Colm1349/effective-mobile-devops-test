# Выбираем версию образа НЕ LATEST, так как потом можем получить проблемы 
FROM python:3.10-alpine3.22

# Создаём nonroot пользователя и группу
RUN addgroup -g 1000 appuser && adduser -u 1000 -G appuser -s /bin/sh -D appuser

# Сменим рабочую директорию
WORKDIR /app

# Скопируем только необходимые файлы
COPY app.py .

# Сменим владелеца файлов на нашего нового appuser'а
RUN chown -R appuser:appuser /app

# Задокументируем порт, себе же проще сделаем =)
EXPOSE 8080

# Healthcheck (используем Python без дополнительных пакетов)
HEALTHCHECK --interval=30s --timeout=5s --retries=3 \
    CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8080/')" || exit 1

# Переключаемся на непривилегированного пользователя
USER appuser

# Запускаем наш мини-сервер
CMD ["python", "app.py"]
