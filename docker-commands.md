# Docker CLI Steps (No Dockerfile)

docker pull python:3.9-slim
docker run -it --name flask-builder --dns 8.8.8.8 python:3.9-slim /bin/bash

# Inside container:
apt update && apt install -y curl
curl -O https://bootstrap.pypa.io/get-pip.py
python get-pip.py
pip install flask==2.3.3
exit

docker cp app.py flask-builder:/app.py
docker commit flask-builder flask-app:v1
docker run -d -p 5000:5000 --name flask-container flask-app:v1 python /app.py
