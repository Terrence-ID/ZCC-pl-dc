FROM python:3.11-slim

WORKDIR /app

# Install system deps (none needed beyond Python base)
# Copy requirements first for better layer caching
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy the rest of the application
COPY . .

# Railway sets $PORT at runtime
ENV PORT=5000
EXPOSE 5000

# Use gunicorn for production
CMD gunicorn "run:app" --bind 0.0.0.0:$PORT --workers 2 --timeout 60 --access-logfile -
