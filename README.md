# 🚀 Sample Node.js App with Docker

This is a simple Node.js application that serves a static HTML page using the built-in `http` module. It is containerized using Docker for easy deployment and portability.

---

## 📁 Project Structure

```
sample-node-app/
├── Dockerfile
├── package.json
├── server.js
├── index.html
├── .gitignore
└── README.md
```

---

## 📦 Requirements

- https://nodejs.org/ (for local development)
- https://www.docker.com/ (for containerization)
- Git (to push to GitHub)

---

## 🛠 Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/sample-node-app.git
cd sample-node-app
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Run Locally

```bash
npm start
```

Visit `http://localhost:3000` in your browser.

---

## 🐳 Docker Usage

### 1. Build the Docker Image

```bash
docker build -t sample-node-app .
```

### 2. Run the Container

```bash
docker run -p 3000:3000 sample-node-app
```

Visit `http://localhost:3000` to view the app.

---

## 📄 File Descriptions

- **`index.html`** – A simple HTML page served by the app.
- **`server.js`** – Node.js server that reads and serves the HTML file.
- **`package.json`** – Project metadata and start script.
- **`Dockerfile`** – Instructions to build the Docker image.
- **`.gitignore`** – Prevents `node_modules` and other files from being committed.

---

## 🧾 License

This project is licensed under the https://opensource.org/licenses/ISC.
