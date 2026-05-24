1- CMD vs ENTRYPOINT
CMD
Sets default command for the container
Can be overridden easily when running the container
Usually used for default arguments or commands

ENTRYPOINT
Sets the main executable of the container
Makes the container behave like a fixed application
Harder to override

---

2- COPY vs ADD

COPY
Simply copies files/folders
Preferred for most use cases
Example: COPY app.py /app/

ADD
Copies files like COPY
Can download files from URLs
Can automatically extract tar files
Example: ADD https://example.com/file.txt /app/

---

# Problem 1

### Run the container hello-world

```
docker run hello-world
```

### Check the container status

```
docker ps -a
```

### Start the stopped container

```
docker start 5266e8326149
```

### Remove the container

```
docker rm 5266e8326149
```

### Remove the image

```
docker rmi 0e579fdfac53
```

---

# Problem 2

### Run container centos or ubuntu in an interactive mode

```
docker run -it ubuntu
```

### Run the following command in the container “echo docker ”

```
root@9b2fa8d47a35:/# echo docker docker
```

### Open a bash shell in the container and touch a file named hello-docker

```
touch hello-docker
```

### Stop the container and remove it. Write your comment about the file hello-docker

```
 exit

 docker stop 8a2fe8d57c55

 docker rm 8a2fe8d57c55
```

-> The file has been deleted after I removed the container

### Remove all stopped containers

```
docker container prune
```

---

# Problem 3

### Deploy a MySQL database called app-database. Use the mysql latest image, and use the -e flag to set MYSQL_ROOT_PASSWORD to P4sSw0rd0!. The container should run in the background.

```
docker pull mysql
docker run -d --name app-database -e MYSQL_ROOT_PASSWORD=P4sSw0rd0! mysql
```

---

# Problem 4:

### Run the image Nginx

```
docker run -p 8080:80 nginx
```

### Add html static files to the container and make sure they are accessible

```docker exec -it nginx bash
cd /usr/share/nginx/html
echo "<h1>this is nabil</h1>">index.html
```

### Commit the container with image name IMAGE_NAME

```
docker commit 26d53dba0925 nabil
```

---

# Problem 5

### Create a python simple app

```
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Hello Docker"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

### Create a dockerfile to containerize the python app

```
FROM python:3.11

WORKDIR /app

COPY requirements.txt .

RUN pip install -r requirements.txt

COPY . .

CMD ["python", "app.py"]
```

### Build the image and test it

```
docker build -t python-app . , docker run -d -p 5000:5000 --name myapp python-app
```

### Push the created image into your docker hub repo

```
docker tag python-app mo7am2dNabil/python-app
docker push mo7am2dNabil/python-app
```
