# 🧩 Docker Compose Complete Guide
---

## 📑 Table of Contents

1. [Docker Compose কী এবং কেন লাগে](#-1-docker-compose-কী-এবং-কেন-লাগে)
2. [docker-compose.yaml তৈরি করা](#-2-docker-composeyaml-তৈরি-করা)
3. [Backend Service লেখা](#-3-backend-service-লেখা)
4. [Backend Run করা](#️-4-backend-run-করা-commands)
5. [Frontend Service যোগ করা](#-5-frontend-service-যোগ-করা)
6. [পুরো Compose ফাইল একসাথে](#-6-পুরো-compose-ফাইল-একসাথে)
7. [MongoDB যোগ করলে কেমন হতো](#-7-mongodb-যোগ-করলে-কেমন-হতো)
8. [Microservices Architecture হলে কেমন হতো](#-8-microservices-architecture-হলে-কেমন-হতো)
9. [Command Cheat Sheet](#-command-cheat-sheet)
10. [Troubleshooting](#-troubleshooting)
11. [Glossary](#-glossary)

---

## 🎯 1. Docker Compose কী এবং কেন লাগে

আগে শিখেছিলে একটা single `docker run` command দিয়ে একটা container চালাতে — port mapping, volume, name সব হাতে টাইপ করে।

**সমস্যা:** যখন app-এ একাধিক service থাকে (যেমন — React frontend + Node backend + MongoDB database), প্রতিটার জন্য আলাদা `docker build` আর লম্বা `docker run` command মনে রেখে টাইপ করা অনেক কষ্টকর আর ভুল হওয়ার সম্ভাবনা বেশি।

**সমাধান — Docker Compose:** সব service-এর configuration একটা মাত্র YAML ফাইলে (`docker-compose.yaml`) লিখে রাখা যায়। তারপর মাত্র একটা command —

```bash
docker compose up
```

— দিয়ে সবগুলো service একসাথে build + run হয়ে যায়। Service-গুলো নিজেদের মধ্যে automatically একটা internal network-এও connect থাকে, ফলে একটা container আরেকটাকে নামের মাধ্যমে খুঁজে পায় (যেমন backend থেকে `mongodb://mongo:27017` লিখলেই database পাওয়া যাবে)।

| আগে (কষ্টের পথ) | এখন (সহজ পথ) |
| --- | --- |
| `docker build backend...` | `docker-compose.yaml` (সব লেখা থাকে) |
| `docker build frontend...` | ↓ |
| `docker run backend` (লম্বা command) | `docker compose up` |
| `docker run frontend` (লম্বা command) | ↓ |
| `docker run mongo` (লম্বা command) | সব service একসাথে চালু |

---

## 📝 2. `docker-compose.yaml` তৈরি করা

Project-এর root folder-এ (যেখানে backend আর frontend folder থাকবে) একটা ফাইল বানাও:

```text
docker-compose.yaml
```

### Version যোগ করা

```yaml
version: '3.8'
```

**এটা কেন লাগে:** Docker Compose file-এর syntax বছরের পর বছর ধরে আপডেট হয়েছে (version 1, 2, 3...)। `version` বলে দেয় Compose কোন rule অনুযায়ী ফাইলটা পড়বে। `3.8` একটা stable, widely-used version — আধুনিক feature (networks, volumes ইত্যাদি) সাপোর্ট করে।

> 💡 নতুন Docker Compose (v2+) এ `version` field আসলে **optional** হয়ে গেছে এবং deprecated warning দেখাতে পারে, কিন্তু শেখার জন্য আর পুরনো tutorial বোঝার জন্য এটা জানা ভালো।

**Structure-এর কাঠামো এভাবে:**

```yaml
version: '3.8'

services:
  service-name-1:
    # এই service-এর configuration
  service-name-2:
    # আরেকটা service-এর configuration
```

`services:`-এর নিচে প্রতিটা container-কে একটা করে নাম (key) দিয়ে define করা হয়।

---

## 🔧 3. Backend Service লেখা

ধরি তোমার backend (Node.js/Express) code একটা `backend/` folder-এ আছে, এবং সেখানে আগের মতোই `Dockerfile` আছে।

```yaml
version: '3.8'

services:
  backend:
    build: ./backend
    container_name: node_c
    ports:
      - '3001:3001'
    volumes:
      - ./backend:/app
      - /app/node_modules
```

### প্রতিটা key-এর মানে

| Key | কাজ | কেন লাগে |
| --- | --- | --- |
| `backend` | Service-এর নাম | এই নাম দিয়েই অন্য service (যেমন frontend) এটাকে খুঁজে পাবে network-এ |
| `build: ./backend` | কোন folder-এর `Dockerfile` দিয়ে image build হবে | আলাদা করে `docker build` command লিখতে হয় না, Compose নিজেই করে দেয় |
| `container_name: node_c` | Container-এর fixed নাম | নাম না দিলে Compose নিজে থেকে `foldername_backend_1` টাইপের নাম দেয় — মনে রাখা কঠিন হয়ে যায় |
| `ports: - '3001:3001'` | Host port : Container port mapping | আগে যেমন `-p 3001:3001` দিতে হতো, এখানে সেটাই list আকারে লেখা |
| `volumes: - ./backend:/app` | Host-এর `backend` folder-কে container-এর `/app`-এর সাথে bind mount করছে | Code change করলে সাথে সাথে container-এ reflect হবে (rebuild ছাড়াই) — Nodemon-এর সাথে মিলিয়ে হট রিলোড পাওয়া যায় |
| `volumes: - /app/node_modules` | Anonymous volume — host-এর `node_modules` container-কে override করবে না | আগের ধাপে শেখা anonymous volume trick — নাহলে host-এ `node_modules` না থাকলে বা ভিন্ন platform হলে error আসবে |

> 🧠 লক্ষ্য করো: `-p` আর `-v` flag গুলো এখন YAML-এর list syntax-এ (`-` দিয়ে শুরু) লেখা হচ্ছে — একই জিনিস, শুধু ফরম্যাট ভিন্ন।

---

## ▶️ 4. Backend Run করা (Commands)

Backend service লেখার পর নিচের ধাপগুলো অনুসরণ করো:

### ধাপ ১ — Terminal পরিষ্কার করা (optional, readability-র জন্য)

```bash
clear
```

### ধাপ ২ — আগে থেকে কোনো container running আছে কিনা দেখা

```bash
docker ps
```

**কেন:** নতুন করে Compose দিয়ে চালানোর আগে পুরনো manual container (যেগুলো তুমি আগে `docker run` দিয়ে বানিয়েছিলে) চলমান থাকলে port conflict (same port আগে থেকেই ব্যবহার হচ্ছে) হতে পারে।

### ধাপ ৩ — পুরনো container গুলো বন্ধ করা

```bash
docker container stop node_c react_c
```

এখানে `node_c` আর `react_c` — আগে manually বানানো দুইটা container-এর নাম (যদি আগে থেকে থাকে)। একসাথে একাধিক নাম দিয়ে সবগুলো stop করা যায়।

### ধাপ ৪ — Unused images পরিষ্কার করা

```bash
docker image prune -a
```

Confirmation চাইবে:

```text
Are you sure you want to continue? [y/N]
yes
```

(অথবা `y`)

**কেন:** পুরনো manual build করা image গুলো (যেগুলো এখন কোনো container ব্যবহার করছে না) মুছে ফেলা হচ্ছে, যাতে Compose পুরোপুরি fresh image build করে এবং কোনো "পুরনো layer ব্যবহার হচ্ছে" ধরনের confusion না হয়।

> ⚠️ `docker image prune -a` তোমার **সব** unused image মুছে দেয় — অন্য কোনো project-এর দরকারি image থাকলে সাবধানে ব্যবহার করো।

### ধাপ ৫ — Compose দিয়ে চালানো

```bash
docker compose up
```

Terminal-এ এমন output দেখবে — প্রথমে build হবে (যদি আগে থেকে image না থাকে), তারপর container চালু হবে:

```text
[+] Building 8.2s (10/10) FINISHED
 => [backend 1/4] FROM node:20
 => [backend 2/4] WORKDIR /app
 => [backend 3/4] COPY . .
 => [backend 4/4] RUN npm install
 => exporting to image
 => naming to node-compose-backend
[+] Running 1/1
 ✔ Container node_c  Created
Attaching to node_c
node_c  | Server running on port 3001
```

✅ **Verify করো:** Browser-এ `http://localhost:3001` খুললে backend response দেখা উচিত।

> 💡 `docker compose up` আর `docker-compose up` — দুটোই কাজ করে (পুরনো systems-এ hyphen সহ `docker-compose` আলাদা tool ছিল, নতুন Docker-এ এটা built-in `docker compose` হিসেবে আসে)।
>
> 💡 Background-এ চালাতে চাইলে `docker compose up -d` ব্যবহার করো — তাহলে terminal logs দেখাবে না, তুমি অন্য কাজ করতে পারবে।

---

## 🎨 5. Frontend Service যোগ করা

এখন React (বা যেকোনো frontend framework) যোগ করা যাক, যা `frontend/` folder-এ আছে এবং port `5173` (Vite-এর default) ব্যবহার করে।

### ধাপ ১ — আগের সব container বন্ধ করা

```bash
docker compose down
```

**কেন `stop` না করে `down`:** `docker compose down` শুধু container বন্ধ করে না, সাথে Compose-এর তৈরি করা network-ও remove করে দেয় — যাতে নতুন configuration দিয়ে fresh শুরু করা যায়।

### ধাপ ২ — Compose file-এ ফিরে গিয়ে frontend service যোগ করা

```yaml
  frontend:
    build: ./frontend
    container_name: react_c
    ports:
      - '5173:5173'
    volumes:
      - ./frontend:/app
      - /app/node_modules
```

এটা ঠিক backend-এর মতোই logic — শুধু path আর port আলাদা।

### ধাপ ৩ — আবার চালানো

```bash
docker compose up
```

✅ **Verify করো:** এখন `docker ps` করলে দুইটা container দেখা উচিত — `node_c` আর `react_c`, দুটোই running। Browser-এ `http://localhost:3001` (backend) এবং `http://localhost:5173` (frontend) — দুটোই কাজ করবে।

---

## 📄 6. পুরো Compose ফাইল একসাথে

```yaml
version: '3.8'

services:
  backend:
    build: ./backend
    container_name: node_c
    ports:
      - '3001:3001'
    volumes:
      - ./backend:/app
      - /app/node_modules

  frontend:
    build: ./frontend
    container_name: react_c
    ports:
      - '5173:5173'
    volumes:
      - ./frontend:/app
      - /app/node_modules
```

**Project structure এমন হবে:**

```text
project-root/
├── docker-compose.yaml
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   └── app.js
└── frontend/
    ├── Dockerfile
    ├── package.json
    └── src/
```

---

## 🍃 7. MongoDB যোগ করলে কেমন হতো

Database-এর জন্য নিজে Dockerfile লেখার দরকার নেই — MongoDB-এর official pre-built image (Docker Hub থেকে) সরাসরি ব্যবহার করা যায়, `build`-এর বদলে `image` key দিয়ে।

```yaml
version: '3.8'

services:
  backend:
    build: ./backend
    container_name: node_c
    ports:
      - '3001:3001'
    volumes:
      - ./backend:/app
      - /app/node_modules
    environment:
      - MONGO_URI=mongodb://mongo:27017/myapp
    depends_on:
      - mongo

  frontend:
    build: ./frontend
    container_name: react_c
    ports:
      - '5173:5173'
    volumes:
      - ./frontend:/app
      - /app/node_modules

  mongo:
    image: mongo:7
    container_name: mongo_c
    ports:
      - '27017:27017'
    volumes:
      - mongo_data:/data/db

volumes:
  mongo_data:
```

### নতুন যা যোগ হলো তার ব্যাখ্যা

| Key | কাজ | কেন লাগে |
| --- | --- | --- |
| `image: mongo:7` | Docker Hub থেকে official MongoDB version 7 image টেনে আনবে | নিজে database-এর Dockerfile লেখার দরকার নেই, MongoDB টিম আগে থেকেই বানিয়ে রেখেছে |
| `environment: - MONGO_URI=...` | Backend container-এর ভিতরে environment variable সেট করছে | Backend code-এ hardcode না করে dynamic ভাবে DB address পাঠানো যায় |
| `mongodb://mongo:27017` | Connection string-এ IP address না দিয়ে `mongo` (service-এর নাম) ব্যবহার হচ্ছে | Docker Compose-এর internal DNS প্রতিটা service-নাম-কে network-এ address হিসেবে চিনে রাখে — এটাই Compose-এর সবচেয়ে বড় সুবিধা |
| `depends_on: - mongo` | Backend চালুর আগে Mongo চালু হবে | নাহলে backend চালু হয়েই database connect করতে গিয়ে fail করতে পারে (mongo তখনো তৈরি হচ্ছে) |
| `volumes: - mongo_data:/data/db` | Named volume — database-এর data স্থায়ীভাবে সংরক্ষণ করবে | Container remove/rebuild করলেও database data হারাবে না; এটা bind mount না, Docker নিজে এই volume manage করে |
| `volumes:` (ফাইলের একদম নিচে) `mongo_data:` | Named volume declare করা | Compose-কে জানাতে হয় এই নামের volume ব্যবহার হবে |

> ⚠️ **সাধারণ ভুল:** MongoDB-এর data রাখতে bind mount (`./data:/data/db`) ব্যবহার না করে named volume (`mongo_data:/data/db`) ব্যবহার করাই ভালো — কারণ MongoDB-এর internal file permission/format নিয়ে bind mount-এ অনেক সময় সমস্যা হয়।

✅ **Verify করো:** `docker compose up` করার পর `docker ps`-এ তিনটা container দেখা উচিত (`node_c`, `react_c`, `mongo_c`)। Backend logs-এ MongoDB connect হওয়ার message দেখা উচিত।

---

## 🧬 8. Microservices Architecture হলে কেমন হতো

উপরের সেটআপে backend একটাই বড় service (monolith) — সব কাজ (user, order, product ইত্যাদি) একটাই Node app করে। **Microservices** architecture-এ প্রতিটা বড় feature-কে আলাদা, independent, ছোট service-এ ভাগ করে ফেলা হয় — প্রতিটার নিজস্ব Dockerfile, নিজস্ব database (বা shared), এবং নিজস্ব port।

```text
                         ┌─────────────────┐
        Browser ───────► │   Frontend      │  (5173)
                         └────────┬────────┘
                                  │
                         ┌────────▼────────┐
                         │  API Gateway    │  (8080)  ← সব request এখানে আসে,
                         └───┬────┬────┬───┘             তারপর ঠিক service-এ পাঠায়
                             │    │    │
                 ┌───────────┘    │    └───────────┐
                 ▼                ▼                ▼
        ┌────────────────┐ ┌─────────────┐ ┌────────────────┐
        │ User Service    │ │ Order Service│ │ Product Service│
        │ (4001)          │ │ (4002)       │ │ (4003)         │
        └────────┬────────┘ └──────┬──────┘ └────────┬───────┘
                  │                 │                  │
                  ▼                 ▼                  ▼
           ┌─────────────┐  ┌─────────────┐   ┌─────────────┐
           │ user_db      │  │ order_db     │   │ product_db  │
           │ (MongoDB)    │  │ (MongoDB)    │   │ (MongoDB)   │
           └─────────────┘  └─────────────┘   └─────────────┘
```

### Compose ফাইলে এমন দেখাবে (উদাহরণ)

```yaml
version: '3.8'

services:
  frontend:
    build: ./frontend
    container_name: react_c
    ports:
      - '5173:5173'
    depends_on:
      - api-gateway

  api-gateway:
    build: ./api-gateway
    container_name: gateway_c
    ports:
      - '8080:8080'
    depends_on:
      - user-service
      - order-service
      - product-service

  user-service:
    build: ./services/user
    container_name: user_c
    ports:
      - '4001:4001'
    environment:
      - MONGO_URI=mongodb://user-db:27017/users
    depends_on:
      - user-db

  order-service:
    build: ./services/order
    container_name: order_c
    ports:
      - '4002:4002'
    environment:
      - MONGO_URI=mongodb://order-db:27017/orders
    depends_on:
      - order-db

  product-service:
    build: ./services/product
    container_name: product_c
    ports:
      - '4003:4003'
    environment:
      - MONGO_URI=mongodb://product-db:27017/products
    depends_on:
      - product-db

  user-db:
    image: mongo:7
    volumes:
      - user_data:/data/db

  order-db:
    image: mongo:7
    volumes:
      - order_data:/data/db

  product-db:
    image: mongo:7
    volumes:
      - product_data:/data/db

volumes:
  user_data:
  order_data:
  product_data:
```

### Monolith vs Microservices — পার্থক্য এক নজরে

| দিক | Monolith (আগেরটা) | Microservices |
| --- | --- | --- |
| Service সংখ্যা | একটা backend সব কাজ করে | প্রতিটা feature আলাদা service |
| Database | একটা shared DB | প্রতিটা service-এর নিজস্ব DB (recommended) |
| Deploy | পুরো app একসাথে deploy | একটা service আলাদাভাবে update/deploy করা যায় |
| Scale | পুরো app scale করতে হয় | শুধু busy service (যেমন order-service) আলাদাভাবে scale করা যায় |
| জটিলতা | শুরুতে সহজ | Setup আর inter-service communication বেশি জটিল |
| কখন ব্যবহার | ছোট/মাঝারি project, শুরুর দিকে | বড়, অনেক team মিলে কাজ করা enterprise-level project |

> 🧠 **Beginner-দের জন্য পরামর্শ:** প্রথমে monolith (একটা backend + একটা DB) দিয়ে শুরু করে ভালোভাবে Docker Compose আয়ত্ত করো। Microservices-এর জটিলতা (service discovery, API gateway, inter-service communication, distributed transactions) আসলে অনেক গভীর বিষয় — এই diagram/example শুধু ধারণা দেওয়ার জন্য, প্রথমেই পুরো architecture বানাতে যাওয়ার দরকার নেই।

---

## ⭐ Command Cheat Sheet

```bash
# Compose চালানো (foreground - logs দেখাবে)
docker compose up

# Background-এ চালানো
docker compose up -d

# Force rebuild করে চালানো (Dockerfile change করলে)
docker compose up --build

# সব বন্ধ করা + network remove
docker compose down

# সব বন্ধ + network + volume সব remove (⚠️ database data-ও মুছে যাবে)
docker compose down -v

# Running containers দেখা
docker compose ps

# একটা নির্দিষ্ট service-এর logs দেখা
docker compose logs backend

# Live logs follow করা
docker compose logs -f backend

# শুধু একটা service restart করা
docker compose restart backend
```

---

## 🛠 Troubleshooting

| সমস্যা | কারণ | সমাধান |
| --- | --- | --- |
| `port is already allocated` | আগের manual container এখনো running আছে | `docker compose down` অথবা `docker ps` দেখে পুরনোটা `docker stop` করো |
| Code change reflect হচ্ছে না | Bind mount ঠিকমতো path দেওয়া হয়নি | `volumes:` অংশে host path আর container path ঠিক আছে কিনা চেক করো |
| Backend থেকে MongoDB connect হচ্ছে না | `depends_on` থাকলেও Mongo প্রস্তুত হওয়ার আগেই backend connect করতে চেষ্টা করছে | Backend code-এ retry logic যোগ করো, অথবা `depends_on` + `healthcheck` ব্যবহার করো |
| `docker compose up` পুরনো code দিয়ে চলছে | Image আগে থেকে cache হয়ে আছে | `docker compose up --build` দিয়ে force rebuild করো |
| Volume-এ পুরনো data থেকে যাচ্ছে | Named volume delete হয়নি | `docker compose down -v` (⚠️ সব data মুছে যাবে, সাবধানে ব্যবহার করো) |
| একটা service অন্যটাকে খুঁজে পাচ্ছে না | `localhost` ব্যবহার করা হয়েছে service নাম-এর বদলে | Container-এর ভিতর থেকে অন্য service-কে address করতে `localhost` না, service-এর নাম ব্যবহার করো (যেমন `mongo`, `user-db`) |

---

## 📖 Glossary

| Term | সহজ ব্যাখ্যা |
| --- | --- |
| **Service** | Compose file-এ define করা একটা container-এর ব্লুপ্রিন্ট |
| **`build` vs `image`** | `build` মানে নিজের Dockerfile থেকে বানাও; `image` মানে Docker Hub থেকে ready-made image টেনে আনো |
| **Named Volume** | Docker নিজে manage করা persistent storage — database data রাখার জন্য উপযুক্ত |
| **Bind Mount** | Host folder সরাসরি container-এ mount করা — live code development-এর জন্য উপযুক্ত |
| **Internal Network** | Compose নিজে থেকে একটা network বানায়, যেখানে সব service একে অপরকে নামে চিনতে পারে |
| **`depends_on`** | একটা service অন্যটার আগে/পরে চালু হওয়ার ক্রম ঠিক করে (startup order, readiness নয়) |
| **API Gateway** | Microservices-এ সব incoming request প্রথমে যেখানে আসে, তারপর সঠিক service-এ route হয় |
