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

Executando a API, é recomendado configrar as rotar do cors de acesso administrativo apenas para origens locais. Não exponha rotas administrativas.

### `POST /admin/login`

**Descrição:** Login de administrador

**Body JSON:**

```json
{
    "username": "admin_01",
    "password": "pass1234#aDMIN",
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
  "username": "admin_01",
  "nome": "Doe Admin",
  "password": "pass1234Admin",
  "password_confirmation": "pass1234Admin"
}
```

**Resposta:**

```json
{
  "message": "Usuário registrado com sucesso!",
  "user": {
    "nome": "Doe Admin",
    "username": "admin_01"
  }
}
```

---

## 📚 Gerenciamento de Livros

Todas as rotas abaixo **exigem token de autenticação JWT** obtida durante o login de usuário.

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
  // Ou mais livros, se tiver...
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
  "autor": "Outro Autor"
  "ano": "Tue, 13 Sep 2005 00:00:00 GMT",
  "genero": "culinaria",
  "sinopse": "Descricao do livro",
}
```

**Resposta:**

```json
{
  "id": 2,
  "titulo": "Novo Livro",
  "autor": "Autor do Livro",
  "ano": "Tue, 13 Sep 2005 00:00:00 GMT",
  "genero": "culinaria",
  "sinopse": "Descricao do livro",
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
  "ano": "Tue, 13 Sep 2005 00:00:00 GMT",
  "genero": "culinaria",
  "sinopse": "Descricao do livro",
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
  "autor": "Autor Atualizado",
  "ano": "2005-09-13",
  "genero": "novo genero",
  "sinopse": "Nova sinopse [..]"
}
```

**Resposta:**

```json
{
  "id": 1,
  "titulo": "Livro Atualizado",
  "autor": "Autor Atualizado"
  "ano": "Tue, 13 Sep 2005 00:00:00 GMT",
  "genero": "novo genero",
  "sinopse": "Nova sinopse [..]"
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
  "autor": "Autor Antigo",
  "ano": "Tue, 13 Sep 2005 00:00:00 GMT",
  "genero": "terror"
  "sinopse": "Sinopse ..."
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

- `400`: Requisição mal formatada ou token inválido.
- `401`: Não autorizado (token ausente ou inválido).
- `404`: Recurso não encontrado.
- `406`: Falha na operação (ex: dados inválidos para login ou registro).
- `201`: Recurso criado com sucesso.
- `200`: Requisição bem-sucedida.