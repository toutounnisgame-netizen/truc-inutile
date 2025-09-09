# Dockerfile for the relevance-engine service
FROM python:3.10-slim as base

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
WORKDIR /app

# Copy requirements and install
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

# Copy the source code
COPY . /app

# Expose no port because this service is designed to be imported by the main API
# but could run standalone via `uvicorn relevance_engine.api.main:app`

CMD ["python", "-c", "import relevance_engine; print('Relevance Engine ready.')"]