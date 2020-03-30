Welcome to the labsFundamentasOfDocker wiki!


Book images---->
https://subscription.packtpub.com/book/networking_and_servers/9781788997027/13/ch13lvl1sec125/zero-downtime-deployments

daemon.json ---> /data/docker
(https://www.mcseccna.cloud/mike-kreuzer-resume/doku.php?id=books_read_by_mike_kreuzer_phd_for_mcse_mct_mcp_mcsa_ccna_azure_cloud_exchange_windows_server_linux)
(https://stackexchange.com/users/12826866/cloud-monk-kreuzer-phd-mcse?tab=accounts)
docker don´t support 32bits architecture, but this is one option:
(https://medium.com/@chrispatten/installing-and-running-docker-on-32-bit-windows-d18b95ee1fc3)
1. installing Oracle’s VirtualBox
2. On PowerShell (install chocolate packege manager for windows)
  choco install docker-machine -y
  docker-machine create --driver virtualbox default   (docker-machine create default --virtualbox-no-vtx-check)
  docker-machine env | Invoke-Expression

3. Create the default host environment:
   docker-machine env default    (docker-machine start default)

4. Connect to the host:
   docker-machine ssh default

5. Verify:
  PS C:\Windows\system32> docker version

6. Run container:
  docker run hello-world

On Ubuntu:
https://stackoverflow.com/questions/37989534/how-to-install-docker-on-32bit-machine-having-ubuntu-12-04



Install kubernet with chocolately:
1. choco install kubernetes-cli
2. choco install minikube
3. minikube start
4. minikube version (kubectl version)

https://kubernetesbootcamp.github.io/kubernetes-bootcamp/1-1.html

Docker commands:
1. Run container:
docker container run alpine echo "Hello World"

Run in background:
docker container run -d --name quotes alpine \
/bin/sh -c "while :; do wget -qO- https://talaikis.com/api/quotes/random; printf '\n';
sleep 5; done"
2. List all containers: docker container ls -l (-a for all, -q just show the name)
3. Delete all containers: docker container rm -force $(docker container ls -a -q)
4. Stop container (send signal SIGTERM afther 10 seconds send signal SIGKILL): 
docker container stop quotes
other way:
export CONTAINER_ID = $(docker container ls | grep quotes | awk '{print $1}')
docker container stop $CONTAINER_ID
5. Start container: docker container start quotes
6. Info container: docker container inspect quotes
docker container inspect -f "{{json .State}}" quotes | jq
7. Exec (-i interactive command -t Terminal emulator -d processes as deamon -e variables):
docker container exec -i -t quotes /bin/sh
ps (exit)
docker container exec -it \
-e MY_VAR="Hello World" \
quotes /bin/sh
# / echo $MY_VAR
Hello World
# / exit
8. For attach to the output:
docker container attach quotes
docker run -d --name nginx -p 8080:80 nginx:alpine
curl -4 localhost:8080
9. Logs:
docker container logs --tail 9 quotes (docker container logs --tail 9 --follow quotes)
10. Search default logs format:
docker info --format '{{.LoggingDriver}}'
Search container logs format:
docker inspect -f '{{.HostConfig.LogConfig.Type}}' <CONTAINER>

11. Update a container:
docker container run -it --name sample alpine /bin/sh
apk update && apk add iputils
12. docker container diff sample
13. docker container commit sample my-alpine
14. docker image history my-alpine

15. Create container from Docker file:
cat > Dockerfile  (documentation https://www.howtogeek.com/199687/how-to-quickly-create-a-text-file-using-the-command-line-in-linux/)
FROM centos:7
RUN yum install -y wget
16. Build the image:
docker image build -t my-centos .

17. Multi-builds:
FROM alpine:3.7 AS build
RUN apk update && \
apk add --update alpine-sdk
RUN mkdir /app
WORKDIR /app
COPY . /app
RUN mkdir bin
RUN gcc hello.c -o bin/hello
FROM alpine:3.7
COPY --from=build /app/bin/hello /app/hello
CMD /app/hello

docker image build -t hello-world-small .

18. Best practices:
RUN apt-get update
RUN apt-get install -y ca-certificates
RUN rm -rf /var/lib/apt/lists/*

--->
RUN apt-get update \
&& apt-get install -y ca-certificates \
&& rm -rf /var/lib/apt/lists/*

19. Saving and load images
docker image save -o ./backup/my-alpine.tar my-alpine
docker image load -i ./backup/my-alpine.tar

20. Pull specific version:
docker image pull alpine:3.5

21. Pushin images (default docker.oi):
docker image tag alpine:latest gnschenker/alpine:1.0
docker login -u gnschenker -p <my secret password>
docker image push gnschenker/alpine:1.0

22. Work with volumes:
docker-machine create node-1 --virtualbox-no-vtx-check
docker-machine start node-1
docker-machine ssh node-1
docker volume create my-data
docker volume inspect my-data (cd /mnt/sda1/var/lib/docker/volumes/my-data/_data)

23. Mounting volumen:
docker container run --name test -it \
-v my-data:/data alpine /bin/sh

# / cd /data
# / echo "Some data" > data.txt
# / echo "Some more data" > data2.txt
# / exit

$ cd /mnt/sda1/var/lib/docker/volumes/my-data/_data
$ ls -l
$ echo "This file we create on the host" > host-data.txt

$ docker container run --name test2 -it \
-v my-data:/app/data \
Centos:7 /bin/bash

24. Removing volumes:
docker container rm -f $(docker container ls -aq)

25. Sharing data between containers:
$ docker container run -it --name writer \
-v shared-data:/data \
alpine /bin/sh

# / echo "I can create a file" > /data/sample.txt

Read only:
$ docker container run -it --name reader \
-v shared-data:/app/data:ro \
ubuntu:17.04 /bin/bash

26. Host volumes:
$ mkdir ~/my-web
$ cd ~/my-web
$ echo "<h1>Personal Website</h1>" > index.html

FROM nginx:alpine
COPY . /usr/share/nginx/html

$ docker image build -t my-website:1.0 .
$ docker container run -d \
-v $(pwd):/usr/share/nginx/html \
-p 8080:80 --name my-site\
my-website:1.0

27. Defining volumes images:
$ docker image pull mongo:3.7
$ docker image inspect \
--format='{{json .ContainerConfig.Volumes}}' \
mongo:3.7 | jq

$ docker run --name my-mongo -d mongo:3.7
Show volumes:
$ docker inspect --format '{{json .Mounts}}' my-mongo | jq

28. Docker system information:
docker version
docker system info

29. resource consumption:
docker system df (docker system df -v)

30. Pruning unused resources:
Containers:
$ docker container prune
Images:
$ docker image prune
Volumes:
$ docker volume prune ($ docker volume prune --filter 'label=demo' --filter 'label=test')

31. Consuming Docker system events:
$ docker system events
Format:
docker system events --format 'Type={{.Type}} Image={{.Actor.Attributes.image}} Action={{.Action}}'

32. Network:
docker network ls
33. Create bridge network:
docker network create --driver bridge sample-net (docker network create --driver bridge --subnet "10.1.0.0/16" test-net)
ip addr (ip addr show eth0)
34. Example add to other network
$ docker container run --name c3 -d --network sample-net \
alpine:latest ping 127.0.0.1
$ docker container run --name c4 -d --network sample-net \
alpine:latest ping 127.0.0.1

35. Connect container to other net
$ docker network connect sample-net c5

Enter to verify
$ docker container exec -it c5 /bin/sh

36. View net info 
docker network inspect test-net

37. Sharing the same network-namespace:
$ docker container run --name web -d --network test-net nginx:alpine
$ docker container run -it --rm --network container:web alpine:latest /bin/sh

38. Map container port to host port:
$ docker container run --name web -P -d nginx:alpine
$ docker container port web ($ docker container inspect web | grep HostPort) ($ docker container ls)

$ docker container run --name web2 -p 8080:80 -d nginx:alpine

39. Docker compose docker-compose.yml, recomended use declarative approach.
version: "3.5"
services:
web:
image: fundamentalsofdocker/ch08-web:1.0
ports:
- 3000:3000
db:
image: fundamentalsofdocker/ch08-db:1.0
volumes:
- pets-data:/var/lib/postgresql/data
volumes:
pets-data:

40. Run docker-compose on background:
$ docker-compose up -d
(connec to data base: docker exec -it bd-pets psql --dbname=pets --username=dockeruser) (https://www.postgresql.org/docs/10/app-psql.html)
41. list conatiners part of docker-compose:
$ docker-compose ps
42. Stop and clean:
$ docker-compose down

https://www.youtube.com/watch?v=IQRattrpoE4   (https://www.youtube.com/watch?v=bGYAkFGkUws)

43. Scale:
$ docker-compose up --scale web=3

44. Build images:
$ docker-compose -f docker-compose.dev.yml build

45. Push images:
$ docker login -u manuelarias -p <password>
$ docker-compose -f docker-compose.dev.yml push


46. DockerSwarm:
$ docker swarm init    ($ docker swarm init --advertise-addr=eth0)

47.Join a swarm cluster:
$ docker swarm join --token <join-token> <IP address>:2377

48. Inspect:
docker node ls
docker node inspect <nodeCode>

49. Promote node to manager:
$ docker-machine ssh node-1 docker node promote node-2 node-3

50. Export join-tocken and ip:
$ export JOIN_TOKEN=$(docker swarm join-token -q worker)
$ export LEADER_ADDR=$(docker node inspect --format "{{.ManagerStatus.Addr}}" self)

51. Creating a Docker Swarm in the cloud: ------> Page 356
$ docker stack deploy -c stack.yaml sample-stack
$ docker stack ls
$ docker service ps sample-stack_whoami 
$ watch docker stack ps sample-stack
$ docker service logs sample-stack_whoami ($ docker service logs 68rjjkdwyci1 )

$ docker container rm -f sample-stack_whoami.2.n21e7ktyvo4b2sufalk0aibzy

$ docker service rm sample-stack_whoami ($ docker stack rm sample-stack_whoami)

Remove a node from Swarm:
On node: $ docker swarm leave
On master: $ docker node rm -f <node ID>

52. Zero downtime deploy ch11/stack.yaml:
$ docker service update --image nginx:1.13-alpine web_web

53. Healt check:
Docker File----->
FROM alpine:3.6
...
HEALTHCHECK --interval=30s \
--timeout=10s
--retries=3
--start-period=60s
CMD curl -f http://localhost:3000/health || exit 1
...

Stack File----->
version: "3.5"
services:
web:
image: example/web:1.0
healthcheck:
test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
interval: 30s
timeout: 10s
retries: 3
start_period: 60s
...

54. Secrets:
Create secret:
$ echo "sample secret value" | docker secret create sample-secret -
Create secret from file:
$ docker secret create other-secret ~/my-secrets/secret-value.txt
Using secrets----->
$ docker service create --name web \
--secret api-secret-key \
--publish 8000:8000 \
fundamentalsofdocker/whoami:latest

Verify the secret:
$ docker exec -it <container ID> cat /run/secrets/api-secret-key

Secrets on Develop:
$ echo "demo secret value" > ./dev-secrets/sample-secret
$ docker container run -d --name whoami \
-p 8000:8000 \
-v $(pwd)/dev-secrets:/run/secrets \
fundamentalsofdocker/whoami:latest

Secrets for legacy apps:
export DEMO_SECRET=`cat /run/secrets/demo-secret`
or in yalm file
...
secrets:
demo-secret: "<<demo-secret-value>>"
other-secret: "<<other-secret-value>>"
yet-another-secret: "<<yet-another-secret-value>>"
...

Update secrets:
$ echo "newPassw0rD" | docker secret create db-password-v2 -
$ docker service update --secret-rm db-password web
$ docker service update \
--secret-add source=db-password-v2, target=db-password \
web


55. Kubernates:
Rolling update
$ kubectl set image deployment/web \
web=fundamentalsofdocker/ch13-web:2.0

Status:
$ kubectl rollout status deploy/web

Roolback:
$ kubectl rollout undo deploy/web


-----> For update the image Page 496



Javascript --> JSHint
React.js ---> www.jscomplete.com/reactful
              www.jscomplete.com/react-beyond-basics
              www.jscomplete.com/react-cfp
Modern relational DATA BASE ---> CockroachDB
              Nice for Job


Scala: https://www.youtube.com/watch?time_continue=230&v=TWdC7DhvD8M&feature=emb_title





For data base MYSQL: https://medium.com/better-programming/customize-your-mysql-database-in-docker-723ffd59d8fb
                     https://medium.com/@backslash112/start-a-remote-mysql-server-with-docker-quickly-9fdff22d23fd
                     https://dev.mysql.com/doc/refman/8.0/en/creating-tables.html


