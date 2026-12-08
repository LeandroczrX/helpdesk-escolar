# HelpDesk Escolar 

Esse projeto foi desenvolvido durante uma avalicão prática sobre Docker e CI/CD.

A proposta foi pegar um sistema feito em PHP e fazer todo o processo de configuração, criação da imagem Docker e publicação na nuvem.

## Como funciona?

Na página inicial, é possível cadastrar um chamado preenchendo o título e a descrição do problema. Os chamados cadastrados aparecem em uma lista, junto com um resumo da quantidade de registros.

## O que foi feito no projeto?

- Criação do Dockerfile para executar o PHP com Apache.
- Configuração do Docker Compose para iniciar os serviços.
- Integração com MySQL e phpMyAdmin no ambiente local.
- Criação de uma imagem Docker própria.
- Configuração do GitHub Actions para automatizar a publicação da imagem.
- Envio da imagem para o Docker Hub.
- Publicação da aplicação no Render.
- Teste de atualização: alteração no código, execução da pipeline e atualização da aplicação publicada.

## Acessar o projeto

**Aplicação online:** https://helpdesk-escolar-latest.onrender.com

**Repositório:** https://github.com/LeandroczrX/helpdesk-escolar

**Docker Hub:** https://hub.docker.com/r/leandrojustino360/helpdesk-escolar

## Executar no computador

Com o Docker Desktop aberto, basta clonar o repositório e executar:

```bash
docker compose up -d --build
```

Depois, acessar:

- http://localhost:8080 — Sistema
- http://localhost:8081 — phpMyAdmin

## O que aprendi

Entendi melhor como funciona a criação de imagens Docker, a comunicação entre containers e como automatizar o processo de publicação de uma aplicação usando GitHub Actions.

Também tive contato com a publicação de uma aplicação em um serviço de hospedagem na nuvem.

---

**Leandro Cezar dos Santos Justino**
