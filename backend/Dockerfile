FROM debian:13.3
WORKDIR /opt
COPY app.py .
RUN apt-get update && \
    apt-get install python3.13 -yq --no-install-recommends && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
EXPOSE 8080
HEALTHCHECK --interval=5m --timeout=3s \
    CMD curl -f http://localhost:8080 || exit 1
ENTRYPOINT ["python3.13", "app.py"]
