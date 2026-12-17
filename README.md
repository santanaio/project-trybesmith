<p align="center">
  <img src="https://cdn.simpleicons.org/typescript/8B5CF6" width="96" alt="Trybesmith">
</p>

<h1 align="center">Trybesmith</h1>

<p align="center">

![linguagem](https://img.shields.io/badge/linguagem-TypeScript-3178C6?logo=typescript&logoColor=white)
![stack](https://img.shields.io/badge/stack-Express-000000?logo=express&logoColor=white)
![stack](https://img.shields.io/badge/stack-MySQL-4479A1?logo=mysql&logoColor=white)
![status](https://img.shields.io/badge/status-concluído-2EA44F)

</p>

> API de uma loja de itens medievais em TypeScript, com arquitetura em camadas e autenticação JWT.

> [!NOTE]
> Projeto desenvolvido durante o curso de Desenvolvimento Web da [Trybe](https://www.betrybe.com/). Veja todos os projetos do curso em [trybe-learning](https://github.com/antonioclp/trybe-learning).

## Funcionalidades

- Arquitetura em camadas: Model, Service e Controller
- CRUD de produtos, usuários e pedidos
- Login com JSON Web Token
- Validações com Joi

## Tecnologias

| Camada | Tecnologias |
| --- | --- |
| API | Node.js, TypeScript, Express |
| Banco de dados | MySQL (mysql2) |
| Segurança | jsonwebtoken, Joi |

## Requisitos

- Node.js 16 ou superior
- Docker e Docker Compose

## Como executar

```bash
git clone https://github.com/antonioclp/project-trybesmith.git
cd project-trybesmith
docker compose up -d
docker exec -it trybesmith bash
npm install
npm run dev
```

## Testes

Os testes precisam do MySQL do `docker compose` em execução:

```bash
npm test
```

## Autoria

Desenvolvido por **Antonio Santana**.

[LinkedIn](https://www.linkedin.com/in/antoniosgn/) · [GitHub](https://github.com/antonioclp)
