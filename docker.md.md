# Introdução ao Docker

## O que é Docker?

Docker é uma plataforma aberta que permite criar, empacotar, distribuir e executar aplicações em containers. 
Containers são unidades leves e portáteis que empacotam o código da aplicação junto com todas as suas dependências, bibliotecas e configurações necessárias para que ela funcione corretamente em qualquer ambiente.

## Para que serve o Docker?

O Docker resolve um problema comum no desenvolvimento e implantação de software: **"Na minha máquina funciona!"**. Com o uso de containers, é possível garantir que o ambiente de execução da aplicação será sempre o mesmo, seja no computador do desenvolvedor, no servidor de testes ou em produção.

Principais finalidades do Docker:

- **Padronização de ambientes**
- **Portabilidade**
- **Rapidez**
- **Isolamento**
- **Escalabilidade**

## Diferença entre Containers e Máquinas Virtuais

| Característica        | Containers (Docker)         | Máquinas Virtuais (VMs)     |
|-----------------------|-----------------------------|-----------------------------|
| Inicialização         | Rápida (segundos)           | Lenta (minutos)             |
| Consumo de recursos   | Baixo                       | Alto                        |
| Isolamento            | Compartilha kernel          | Sistema operacional completo|
| Portabilidade         | Alta                        | Menor                       |

## Componentes Principais do Docker

- **Docker Engine**
- **Dockerfile**
- **Imagem**
- **Container**
- **Docker Hub**

## Exemplos de uso

- Executar bancos de dados como MySQL, PostgreSQL, MongoDB em containers
- Criar ambientes de desenvolvimento consistentes
- Implantar aplicações com facilidade
- Testar diferentes versões de uma aplicação ou dependência

## Conclusão

Docker é uma ferramenta essencial no mundo DevOps. Ele simplifica o desenvolvimento, o teste e a implantação de aplicações ao garantir consistência, portabilidade e eficiência.