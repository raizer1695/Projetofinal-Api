# Projetofinal-Api
# 🚀 API de Tarefas (Node.js + SQLite)

Projeto completo de API REST desenvolvido com Node.js, Express e SQLite, contendo autenticação JWT, CRUD completo, filtros, paginação e testes automatizados.

## Instalação

```bash
npm install
```

---

## Como executar

```bash
node server.js
```

Servidor rodará em:

```
http://localhost:3000
```

---

## Autenticação

A API utiliza JWT.

Envie o token no header:

```
Authorization: JWT_TOKEN
```

---

## Rotas da API

###  Auth

#### POST /register

Criar usuário

```json
{
  "email": "teste@email.com",
  "password": "123456"
}
```

#### POST /login

Login do usuário

```json
{
  "email": "teste@email.com",
  "password": "123456"
}
```

---

### Tasks

#### GET /tasks

Listar tarefas com paginação e filtros

Exemplo:

```
/tasks?page=1&limit=5&status=pending&sort=id
```

---

#### POST /tasks

Criar tarefa

```json
{
  "title": "Estudar",
  "description": "Node.js",
  "status": "pending"
}
```

---

#### PUT /tasks/:id

Atualizar tarefa

---

#### DELETE /tasks/:id

Deletar tarefa

---

## Filtros e Paginação

* `page` → número da página
* `limit` → quantidade por página
* `status` → pending | done
* `sort` → campo para ordenação

---

## Testes

Executar testes:

```bash
npm test
```

---

## Deploy

### Render

1. Acesse: [https://render.com](https://render.com)
2. Criar Web Service
3. Conectar repositório
4. Build: `npm install`
5. Start: `node server.js`

---

### Railway

1. Acesse: [https://railway.app](https://railway.app)
2. New Project
3. Deploy via GitHub

---

## 📬 Postman

Importe a collection incluída no projeto para testar todas as rotas.
