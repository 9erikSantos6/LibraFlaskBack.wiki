Esta API RESTful fornece endpoints para autenticação de usuários, administração, e gerenciamento de livros.

## 🔐 Autenticação

Todas as rotas protegidas exigem um header:

```http
Authorization: Bearer <JWT_TOKEN>
```

---

## 🧭 Rotas Públicas

### `GET /`

**Descrição:** Verifica se a API está funcionando.
**Resposta:**

```json
{
  "message": "Hi, human!"
}
```

---

## 👤 Autenticação de Usuários

### `POST /auth/login`

**Descrição:** Login de usuário comum.
**Body JSON:**

```json
{
  "email": "email.example@email.com",
  "password": "senha"
}
```

**Resposta:**

```json
{
  "access_token": "<JWT_TOKEN>"
}
```

---

### `POST /auth/registrar`

**Descrição:** Registrar novo usuário comum.
**Body JSON:**

```json
{
	"username": "user01",
	"nome": "Jhon User",
	"password": "pass1234",
	"email": "email.example@email.com",
	"password_confirmation": "pass1234"
}
```

**Resposta:**

```json
{
  "message": "Usuário registrado com sucesso!",
  "user": {
    "email": "email.example@email.com",
    "nome": "Jhon User",
    "username": "user01"
  }
}
```

---

## 🛡️ Rotas de Administrador

### `POST /admin/login`

**Descrição:** Login de administrador.
**Body JSON:**

```json
{
  "username": "admin",
  "password": "senha"
}
```

**Resposta:**

```json
{
  "access_token": "<JWT_TOKEN>"
}
```

---

### `POST /admin/registrar`

**Descrição:** Registrar novo administrador.
**Body JSON:**

```json
{
  "username": "admin",
  "password": "senha"
}
```

**Resposta:**

```json
{
  "message": "Administrador registrado com sucesso!"
}
```

---

## 📚 Gerenciamento de Livros

Todas as rotas abaixo **exigem autenticação JWT**.

---

### `GET /livros/`

**Descrição:** Lista todos os livros do usuário autenticado.
**Headers:**

```
Authorization: Bearer <JWT_TOKEN>
```

**Resposta:**

```json
[
  {
    "id": 1,
    "titulo": "Livro A",
    "autor": "Autor A"
    "ano": "Tue, 13 Sep 2005 00:00:00 GMT",
    "genero": "culinaria",
    "sinopse": "Descricao do livro",
  }
]
```

---

### `POST /livros/`

**Descrição:** Cria um novo livro para o usuário autenticado.
**Headers:**

```
Authorization: Bearer <JWT_TOKEN>
```

**Body JSON:**

```json
{
  "titulo": "Novo Livro",
  "autor": "Autor do Livro"
}
```

**Resposta:**

```json
{
  "id": 1,
  "titulo": "Novo Livro",
  "autor": "Autor do Livro"
}
```

---

### `GET /livros/<livro_id>`

**Descrição:** Recupera um livro específico.
**Headers:**

```
Authorization: Bearer <JWT_TOKEN>
```

**Resposta:**

```json
{
  "id": 1,
  "titulo": "Livro A",
  "autor": "Autor A"
}
```

---

### `PUT /livros/<livro_id>`

**Descrição:** Atualiza completamente um livro existente.
**Headers:**

```
Authorization: Bearer <JWT_TOKEN>
```

**Body JSON:**

```json
{
  "titulo": "Livro Atualizado",
  "autor": "Autor Atualizado"
}
```

**Resposta:**

```json
{
  "id": 1,
  "titulo": "Livro Atualizado",
  "autor": "Autor Atualizado"
}
```

---

### `PATCH /livros/<livro_id>`

**Descrição:** Atualiza parcialmente um livro.
**Headers:**

```
Authorization: Bearer <JWT_TOKEN>
```

**Body JSON:**

```json
{
  "titulo": "Novo Título"
}
```

**Resposta:**

```json
{
  "id": 1,
  "titulo": "Novo Título",
  "autor": "Autor Antigo"
}
```

---

### `DELETE /livros/<livro_id>`

**Descrição:** Remove um livro do usuário autenticado.
**Headers:**

```
Authorization: Bearer <JWT_TOKEN>
```

**Resposta:**

```json
{
  "message": "Livro removido com sucesso."
}
```

---

## ❗️ Códigos de Erro Comuns

* `400`: Requisição mal formatada ou token inválido.
* `401`: Não autorizado (token ausente ou inválido).
* `404`: Recurso não encontrado.
* `406`: Falha na operação (ex: dados inválidos para login ou registro).
* `201`: Recurso criado com sucesso.
* `200`: Requisição bem-sucedida.
