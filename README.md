# Docker Compose – Microservices Lab

Questo repository contiene un semplice esercizio su **microservizi** basato su **Docker Compose**.

Sono presenti tre microservizi indipendenti:
- `users`
- `threads`
- `post`

Ogni microservizio espone una **API REST** ed è eseguito in un **container Docker**.

---

## Prerequisiti
- Docker
- Docker Compose

Verifica:

~$ docker --version  
~$ docker compose version

## Avvio
Clona il repository:
~$ git clone https://github.com/paolobelloni-its/docker-compose.git  
~$ cd docker-compose

Lancia i container:  
~$ docker compose up (-d)

Verifica che i container siano attivi:  
~$ docker compose ps  

## Uso della API  
~$ curl http://localhost:3001/  
~$ curl http://localhost:3001/api/users  
~$ curl http://localhost:3001/api/users/1  

~$ curl http://localhost:3002/  
~$ curl http://localhost:3002/api/threads/  
~$ curl http://localhost:3002/api/threads/1  

~$ curl http://localhost:3003/  
~$ curl http://localhost:3003/api/posts/by-user/1  
~$ curl http://localhost:3003/api/posts/in-thread/1  

## Arrestare i container
~$ docker compose down

