Configuração dos Containers -> Dockerfile do Ghostscript

FROM ubuntu:20.04
RUN apt-get update && apt-get install -y ghostscript
RUN apt-get install -y python3-pip
RUN pip3 install flask
COPY gs_service.py /app/gs_service.py
WORKDIR /app
CMD ["python3", "gs_service.py"]