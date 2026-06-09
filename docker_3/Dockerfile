FROM python:3.9-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

RUN groupadd -r appuser && useradd -r -g appuser -u 1000 appuser

RUN chown -R appuser:appuser /app

USER appuser

COPY . .

EXPOSE 8080

CMD ["python", "app.py"]