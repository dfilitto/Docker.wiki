# Guia Docker – Wiki DevOps

Este repositório faz parte do conteúdo da disciplina de **DevOps** e tem como objetivo introduzir os conceitos fundamentais do Docker.

## 📌 Índice

- [📦 O que é Docker](./docker.md)
- [🚀 Comandos Básicos](#comandos-básicos)
- [📁 Estrutura de um Dockerfile](#estrutura-de-um-dockerfile)
- [📚 Recursos e Tutoriais](#recursos-e-tutoriais)
- [🧪 Exemplos de Uso](#exemplos-de-uso)

## 🚀 Comandos Básicos

```bash
docker version
docker ps
docker ps -a
docker run nome-da-imagem
docker run -it ubuntu bash
docker build -t nome-da-imagem .
docker rm id-ou-nome-do-container
docker rmi nome-da-imagem
docker exec -it id-container bash
```

## 📁 Estrutura de um Dockerfile

```Dockerfile
FROM node:18
WORKDIR /app
COPY . .
RUN npm install
CMD ["npm", "start"]
```

## 📚 Recursos e Tutoriais

- [Documentação Oficial do Docker](https://docs.docker.com/)
- [DockerHub – Repositório de Imagens](https://hub.docker.com/)
- [Guia de Docker para Iniciantes (PT-BR)](https://www.docker.com/blog/docker-para-iniciantes/)
- [Curso gratuito de Docker na Udemy (PT-BR)](https://www.udemy.com/course/docker-para-iniciantes/)

## 🧪 Exemplos de Uso

- Subir um servidor web (Nginx, Apache)
- Subir um banco de dados (PostgreSQL, MySQL, MongoDB)
- Executar aplicações web (Node.js, Python, PHP)
- Criar ambientes isolados para projetos diferentes

## 🤝 Contribuição

Contribua com exemplos, correções ou novos conteúdos via Pull Request.