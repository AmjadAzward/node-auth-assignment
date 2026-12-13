<div align="center">

![Node.js Authentication](assets/banner.svg)

[![Live on Vercel](https://img.shields.io/badge/Live_demo-Vercel-17152D?style=for-the-badge&logo=vercel)](https://node-auth-assignment.vercel.app)
![Node.js](https://img.shields.io/badge/Node.js-287451?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-5-5038CA?style=for-the-badge&logo=express)
![bcrypt](https://img.shields.io/badge/bcrypt-6-007D83?style=for-the-badge)
![JWT](https://img.shields.io/badge/JWT-1_hour-B43673?style=for-the-badge&logo=jsonwebtokens)

**An Express API that hashes passwords with bcrypt and protects profiles with JSON Web Tokens.**

[Try the demo](https://node-auth-assignment.vercel.app) · [Run locally](#run-locally) · [API](#api)

</div>

## Try it

Enter a test username and password, click **Register**, then click **Log in**. The page sends your token to the profile endpoint and displays its response.

> [!IMPORTANT]
> Use test credentials only. Each server instance keeps its own users in memory. Accounts disappear on restart and may be unavailable if Vercel routes a request to a different instance.

## Run locally

```bash
git clone https://github.com/AmjadAzward/node-auth-assignment.git
cd node-auth-assignment
npm ci
npm start
```

Open [localhost:3000](http://localhost:3000).

## API

Send the username and password as JSON, for example `{"username":"alex","password":"demo-only"}`.

| Method | Route | Input | Success |
| --- | --- | --- | --- |
| POST | `/register` | Username and password | `201` Account created |
| POST | `/login` | Same credentials | `200` Token valid for one hour |
| GET | `/profile` | `Authorization: Bearer <token>` | `200` Personalized greeting |

Invalid credentials and duplicate usernames return `400`. Missing or invalid tokens return `401`.

## Vercel

Import the repository as an Express project and set `JWT_SECRET` to a random secret in Vercel before deploying. Without this variable, each process generates its own signing key at startup.
