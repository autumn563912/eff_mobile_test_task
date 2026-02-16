FROM debian:13.3
RUN apt-get update && \
    apt-get install python3.13 -yq --no-install-recommends
WORKDIR /opt
COPY app.py .
ENTRYPOINT python3.13 app.py
