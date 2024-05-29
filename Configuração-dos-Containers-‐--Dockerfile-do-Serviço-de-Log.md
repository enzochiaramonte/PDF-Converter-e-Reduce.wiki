Configuração dos Containers -> Dockerfile do Serviço de Log

FROM ubuntu:20.04
RUN apt-get update && apt-get install -y python3-pip
RUN pip3 install flask
COPY log_service.py /app/log_service.py
WORKDIR /app
CMD ["python3", "log_service.py"]