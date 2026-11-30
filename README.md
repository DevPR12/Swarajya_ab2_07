# 🩸 Swarajya: Blood Donation Platform (Prototype)

A full-stack web platform that connects **blood donors, patients and hospitals** so that urgent requests reach the right donor fast. This repository is the **hackathon prototype**. The more complete version of the idea lives in **[Sangivani](https://github.com/DevPR12/Sangivani)**.

![React](https://img.shields.io/badge/React_19-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase_Auth-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000?style=flat-square&logo=express)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)

## ✨ Features

**Built**
- 🔐 Sign-up and login with **Firebase Authentication** (email/password and Google sign-in)
- 🧭 Responsive navigation and client-side routing with React Router
- 🖥️ Express REST API connected to **MongoDB** with Mongoose

**Planned**
- 🔎 Find donors by blood group and location
- 🆘 One-tap SOS request to nearby donors
- 📝 Blood request form for patients and hospitals

## 🗂️ Project structure

```
Swarajya_ab2_07/
├── Frontend/            # React + Vite + Tailwind client
│   └── src/
│       ├── components/  # Home, Login, Signup, FindDonor, RequestBlood, SOS, Contact, Navbar
│       ├── firebase.jsx # Firebase Auth setup
│       └── App.jsx      # Routes
└── Backend/             # Node.js + Express API
    ├── server.js
    └── .env.example
```

## 🚀 Run locally

**Prerequisites:** Node.js 18+ and a MongoDB connection string (e.g. MongoDB Atlas).

```bash
# 1. Backend
cd Backend
cp .env.example .env      # then fill in your MONGO_URI
npm install
node server.js            # http://localhost:5000

# 2. Frontend (in a new terminal)
cd Frontend
npm install
npm run dev               # http://localhost:5173
```

## 🛣️ Routes

| Path | Page |
|---|---|
| `/` | Home |
| `/request` | Request blood |
| `/donors` | Find donors |
| `/sos` | Emergency SOS |
| `/contact` | Contact |
| `/login`, `/signup` | Authentication |

## 📄 License

[MIT](LICENSE) © Devashish Rahate
