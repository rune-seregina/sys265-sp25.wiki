**Installing Docker & Docker Compose:**
* `sudo apt install apt-transport-https ca-certificates curl software-properties-common`
* `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`
* `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"`
* `apt-cache policy docker-ce`
* `sudo apt install docker-ce`
* `sudo systemctl status docker`
* `sudo usermod -aG docker rune`
* `su - rune`
* `groups`
* `docker version` 
* `sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`
* `sudo chmod +x /usr/local/bin/docker-compose`
* `docker-compose --version`
***
Sample Python web app:
* `mkdir python-docker-app`
* `cd python-docker-app`
* `vi app.py`
<br></br>
```
from flask import Flask
 
app = Flask(__name__)
 
@app.route('/')
def hello():
   return "Hello, Docker!"
 
if __name__ == "__main__":
   app.run(debug=True, host='0.0.0.0')
```
<br></br>
* `vi requirements.txt`
<br></br>
```
Flask==2.3.2
```
<br></br>
* `vi Dockerfile`
<br></br>
```
FROM python:3.9-slim

WORKDIR /app
COPY app.py /app/app.py

RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

COPY requirements.txt .
RUN pip install --no-cache-dir --upgrade pip && \
    pip install --no-cache-dir -r requirements.txt

COPY . /.

CMD ["python", "app.py"]

EXPOSE 5000
```
<br></br>
* `docker build -t python-docker-image .`
* `docker run -d -p 8000:5000 python-docker-image`
* `docker ps`
*** 
**Converting this to a multi-container Docker Compose with a Redis Database:**
* `vi app.py`
<br></br>
```
from flask import Flask
import redis

app = Flask(__name__)
redis_client = redis.Redis(host='redis', port=6379)

@app.route('/')
def hello():
   visit_count = redis_client.incr('visits')
   return f"Hello, Docker! This page has been viewed {visit_count} times."

if __name__ == "__main__":
   app.run(debug=True, host='0.0.0.0')
```
<br></br>
* vi requirements.txt
<br></br>
```
Flask==2.3.2
redis==4.5.5
```
<br></br>
* vi docker-compose.yml
<br></br>
```
version: '3.8'

services:
  web:
    build: .
    ports:
      - "8000:5000"
    environment:
      - FLASK_ENV=development
    depends_on:
      - redis
    volumes:
      - ./:/app

  redis:
    image: "redis:alpine"
    volumes:
      - redis_data:/data

volumes:
  redis_data:
```
<br></br>
* `docker compose up --build`
<br></br>

Now looks like this!

<br></br>
![image](https://github.com/user-attachments/assets/4e0d6b3a-aad7-4a63-814b-b320222178a4)

<br></br>
Time for some upgrades to the page.
* vi app.py
<br></br>
```
from flask import Flask
import redis

app = Flask(__name__)
redis_client = redis.Redis(host='redis', port=6379)

@app.route('/')
def hello():
    visit_count = redis_client.incr('visits')
    html = f"""
    <!DOCTYPE html>
    <html>
    <head>
        <title>Docker Visitor Counter</title>
    </head>
    <body style="background-color:#f0f0f0; text-align:center; padding-top:50px;">
        <h1 style="color:#333;">Hello, Docker!</h1>
        <p style="font-size:1.2em;">This page has been viewed <strong>{visit_count}</strong> times.</p>
    </body>
    </html>
    """
    return html

if __name__ == "__main__":
    app.run(debug=True, host='0.0.0.0')
```
<br></br>
* docker compose up --build

Looks better!

<br></br>
![image](https://github.com/user-attachments/assets/6722807f-ed50-4662-83ae-57b70e8b2533)
***
* `docker ps`
* `docker exec -it python-docker-app-redis-1 sh`
* `redis-cli`
* `GET visits`