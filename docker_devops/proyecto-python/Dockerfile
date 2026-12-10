FROM ubuntu:24.04

RUN apt-get update && \
    apt-get install -y python3 && \
    rm -rf /var/lib/apt/lists/* && \
    echo "Bienvenido al laboratorio DevOps" > /mensaje.txt

CMD ["python3", "-c", "print(open('/mensaje.txt').read().strip())"]
