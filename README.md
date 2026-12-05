<h1 align="center">Hi, I'm Oshunyingbo Adedeji 👋</h1>
<h3 align="center">Software Engineer · Full-Stack | Java Backend</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/oshunyingboadedeji"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:osunyingboadedeji1@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://kingz1127.github.io/voting-system"><img src="https://img.shields.io/badge/Live%20Demo-Voting%20System-1F3A5F?style=for-the-badge&logo=githubpages&logoColor=white" alt="Voting System Demo"/></a>
</p>

---

## 👨‍💻 About Me

I'm a software engineer based in Lagos, Nigeria, specializing in **Java Backend (Spring Boot)** and **Full-Stack** development. I build secure, scalable REST APIs and microservices, integrate fintech payment gateways like **Paystack**, and design role-based security systems. I enjoy turning business requirements into reliable, well-structured software.

- 🔭 Currently building microservices with Spring Boot, Kafka, Docker and Kubernetes
- 🎓 Studying Software Engineering at NIIT Fortesoft (2024 – 2026)
- 💼 Software Engineer (Java Backend) at TheInnerCityMission
- 📫 Reach me at **osunyingboadedeji1@gmail.com**

---

## 🛠️ Tech Stack

**Backend**

![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring%20Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express.js-000000?style=flat-square&logo=express&logoColor=white)

**Frontend & Mobile**

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Android](https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

**Databases**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white)

**DevOps & Tools**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=flat-square&logo=swagger&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

**Security & Integrations:** JWT · RBAC · BCrypt · HMAC-SHA512 signature verification · Paystack · Twilio (WhatsApp) · Termii (SMS) · Google Maps Geocoding API

---

## 🚀 Featured Projects

### 🗳️ [Nigerian Political Voting System](https://kingz1127.github.io/voting-system)
A microservices-based election simulation platform modeling Nigerian election structures (Presidential, Governor, Senate, House of Reps, Chairman, Councillor).

- 4-role RBAC model: `VOTER`, `ADMIN`, `SUPPORT`, `SUPER_ADMIN`
- Selfie validation pipeline plus facial cross-check at vote time using short-lived, single-use tokens
- Anti-fraud checks: duplicate/manipulation-suspect detection, fail-closed handling of revoked accounts, geo-jurisdiction enforcement with VPN detection
- Pagination, filtering and DB indexing across all list endpoints
- 14 Docker containers running healthy in a local Compose stack

**Stack:** Java 17 · Spring Boot 3 · Spring Security · Kafka · PostgreSQL (Supabase) · Docker · Kubernetes · React 18 · Vite · TypeScript · React Native · TanStack Query · Tailwind CSS

> *Educational/portfolio project. Not affiliated with INEC or NIMC.*

### 🌍 ICM Global Outreach & Donation Platform
Volunteer and donation management system with a 3-tier hierarchy (User, Admin, Super-Admin).

- Secure **Paystack** payments (NGN/USD) with server-side verification and webhook fail-safes
- **KingsChat OAuth2** social login with profile sync
- Multi-channel notifications: Firebase (FCM), Brevo (email), Twilio/WhatsApp
- Advanced filtering with **JPA Specifications**; geocoding via Google Maps for CSV bulk uploads
- **~40% faster API responses** by moving notifications and emails to async processing (`@Async`)

**Stack:** Spring Boot 3 · PostgreSQL · Paystack · Firebase · Twilio · Brevo

### 🏨 Hotel Booking System
Spring Boot + MySQL booking platform with room management, check-in/check-out logic, date-based availability, and separate customer and admin interfaces.

### ✈️ Travel & Booking Platforms
Dynamic passenger forms (adults and children), seat selection logic, dashboards with calendar views, and role-based access, backed by Supabase and MongoDB.

### 🎵 Android Music Player & React Native Audio Player
Android (Java) player with ExoPlayer, MediaSession controls, background playback and Bluetooth media button support, plus a React Native/Expo audio streaming app with background playback.

### 🎓 Fresher-Hub
Web platform with Supabase authentication/authorization, real-time database operations and user profile management.

---

## 📬 Let's Connect

I'm open to Java backend and full-stack opportunities. Feel free to reach out on [LinkedIn](https://www.linkedin.com/in/oshunyingboadedeji) or by [email](mailto:osunyingboadedeji1@gmail.com).

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=kingz1127&show_icons=true&theme=default&hide_border=true" alt="GitHub stats" height="150"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=kingz1127&layout=compact&hide_border=true" alt="Top languages" height="150"/>
</p>
