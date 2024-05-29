Configuração dos Containers -> Dockerfile do pdftotext

FROM ubuntu:20.04
RUN apt-get update && apt-get install -y poppler-utils
RUN apt-get install -y python3-pip
RUN pip3 install flask
COPY pdftotext_service.py /app/pdftotext_service.py
WORKDIR /app
CMD ["python3", "pdftotext_service.py"]
