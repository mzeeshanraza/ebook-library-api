<div align="center">

# 📚 eBook Library API

**A type-safe REST API for an online eBook library — built with Node.js, Express, TypeScript and MongoDB.**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![JWT](https://img.shields.io/badge/Auth-JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)

</div>

## ✨ Features

- **User registration & login** with JWT access tokens
- **Password hashing** with bcrypt — plain passwords are never stored
- **Centralized error handling** via a global Express error middleware and `http-errors`
- **Typed config layer** — environment variables loaded once and frozen
- **Feature-based folder structure** (router → controller → model → types)
- **Code quality tooling** — ESLint (typescript-eslint) and Prettier

## 🏗️ Project structure

```
.
├── server.ts                  # Entry point: connects DB, starts server
└── src
    ├── app.ts                 # Express app, routes, error middleware
    ├── config
    │   ├── config.ts          # Typed environment config
    │   └── db.ts              # MongoDB connection (Mongoose)
    ├── middlewares
    │   └── globalErrorHandler.ts
    ├── types
    └── user
        ├── userRouter.ts      # /api/users routes
        ├── userController.ts  # register & login logic
        ├── userModel.ts       # Mongoose schema
        └── userTypes.ts
```

## 🔌 API endpoints

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/` | Health check |
| `POST` | `/api/users/register` | Create an account, returns a JWT |
| `POST` | `/api/users/login` | Log in with email & password, returns a JWT |

**Example — register**

```http
POST /api/users/register
Content-Type: application/json

{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "password": "secret123"
}
```

## 🚀 Getting started

```bash
git clone https://github.com/mzeeshanraza/ebook-library-api.git
cd ebook-library-api
npm install
cp .env.example .env   # then fill in your own values
npm run dev
```

## 🗺️ Roadmap

- [ ] Book CRUD with cover & PDF uploads
- [ ] Auth middleware to protect book routes
- [ ] Request validation
- [ ] API docs (Swagger / OpenAPI)

---

<div align="center">
Built by <a href="https://github.com/mzeeshanraza">Muhammad Zeeshan Raza</a>
</div>
