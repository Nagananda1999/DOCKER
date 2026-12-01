FROM python:3.10-slim

WORKDIR /app

COPY requirements.txt .

RUN pip install -r requirements.txt

COPY . .

EXPOSE ${VOTE_APP_PORT}

CMD ["python", "app.py"]
# CMD ["gunicorn", "app:app", "--bind", "${VOTE_HOSTNAME}:${VOTE_APP_PORT}", "--workers", "3"]