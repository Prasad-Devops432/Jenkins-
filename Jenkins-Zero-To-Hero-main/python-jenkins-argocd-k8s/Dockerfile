# Django 3.2 supports Python 3.9 and earlier, so pin the base image version
FROM python:3.9-slim

ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1

WORKDIR /app

RUN pip install --no-cache-dir django==3.2

COPY . .

# Create the database and make the app folder writable by the non-root user
RUN python manage.py migrate \
    && useradd --create-home appuser \
    && chown -R appuser /app

USER appuser

EXPOSE 8000

CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]
