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
* `docker version` (test)
* docker compose // guide used: https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-compose-on-ubuntu-20-04
* `sudo curl -L "https://github.com/docker/compose/releases/download/1.29.2/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose`
* `sudo chmod +x /usr/local/bin/docker-compose`
* `docker-compose --version`
***
Sample Python web app:
* `mkdir python-docker-app`
* `cd python-docker-app`
* `vi app.py`
  * ![image](https://github.com/user-attachments/assets/9b2a3a35-a33e-44b6-a36a-6e43590a8336)
* `vi requirements.txt`
  * ![image](https://github.com/user-attachments/assets/14e60428-8f2b-4cb1-9828-0d73e097945b)
* `vi Dockerfile`
  * ![image](https://github.com/user-attachments/assets/daa61f6a-7ae1-40e0-b65b-538c768f3dfa)
* `docker build -t python-docker-image .`
* `docker run -d -p 8000:5000 python-docker-image`
* `docker ps`
*** 
**Converting this to a multi-container Docker Compose with a Redis Database:**
* `vi app.py`
> from flask import Flask
> import redis
> 
> app = Flask(__name__)
> redis_client = redis.Redis(host='redis', port=6379)
> 
> @app.route('/')
> def hello():
>    visit_count = redis_client.incr('visits')
>    return f"Hello, Docker! This page has been viewed {visit_count} times."
> 
> if __name__ == "__main__":
    app.run(debug=True, host='0.0.0.0')


