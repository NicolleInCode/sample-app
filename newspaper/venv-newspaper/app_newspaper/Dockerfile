FROM python:3.10-slim

WORKDIR /app


RUN apt-get update && apt-get install -y \
    default-jre \
    pkg-config \
    default-libmysqlclient-dev \
    build-essential


COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt


COPY . .


CMD ["python", "manage.py", "runserver", "0.0.0.0:8000"]