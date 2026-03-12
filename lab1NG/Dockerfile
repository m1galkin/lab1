FROM python:3.11

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY lab1NG.py .

EXPOSE 4200

CMD ["uvicorn", "lab1NG:app", "--host", "0.0.0.0", "--port", "4200"]