# syntax=docker/dockerfile:1.19
# check=error=true
# Relay from the Pi 5 satellite to the Nest Mini (benoit-bremaud/confiture#18).
FROM python:3.15.3-slim-trixie@sha256:b70a7fb3e60ceaf202ec9643be7d05cfddd334840ec58c54cda64242d743e41d
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY relay.py main.py ./
USER 1000:1000
ENV PYTHONUNBUFFERED=1
# The relay listens on nothing: this only confirms the container is up; main.py logs reconnects.
HEALTHCHECK --interval=60s --timeout=5s CMD ["python", "-c", "import os; os.kill(1, 0)"]
CMD ["python", "main.py"]
