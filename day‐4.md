docker container run -d--name nginx-1 -p 80:80 nginx
docker container ls
docker swarm init --advertise-addr=192.168.0.13

docker swarm join --token
SWMTKN-1-621hdy7u66x8ls8nnvq45ce7hv665sdntyr5mhv6apsw7tb2tt-626ezmw641rg04hr67cgoqjk0 192.168.0.13:2377

ssh-keygen