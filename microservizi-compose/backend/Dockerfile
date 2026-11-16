FROM python:3.12-slim

WORKDIR /app

RUN apt-get update && apt-get install -y git

RUN git clone https://github.com/mmenapace/SomeBankingApp.git

WORKDIR /app/SomeBankingApp/backend

RUN pip install --no-cache-dir -r requirements.txt fastapi

EXPOSE 8000

CMD ["python", "-m", "uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8000"]