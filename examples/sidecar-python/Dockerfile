FROM python:3.15-slim@sha256:08a4c22c92b79ec821a7ad49768480039ee5b7accac3955228e75366e30abc8e
WORKDIR /app
COPY sidecar.py .
USER nobody
EXPOSE 8090
CMD ["python", "-u", "sidecar.py"]
