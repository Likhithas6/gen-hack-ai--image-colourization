# Image Colorization using GANs 🎨

This project is a complete boilerplate containing a **Streamlit Frontend** (with an alternative vanilla `index.html`) and a **FastAPI Backend**, ready for deploying a Deep Learning GAN Image Colorization model.

## 📂 Project Structure

```text
img-color-pc/
│
├── frontend/
│   ├── app.py              # 🎈 Streamlit User Interface
│   ├── index.html          # 🌐 Vanilla HTML/JS UI (Alternative)
│   ├── requirements.txt    # Frontend dependencies
│   └── Dockerfile          # Deployment dockerfile for frontend
│
├── backend/
│   ├── main.py             # ⚡ FastAPI Server (Hosts the GAN model)
│   ├── requirements.txt    # Backend dependencies (PyTorch/TF goes here)
│   └── Dockerfile          # Deployment dockerfile for backend
│
└── docker-compose.yml      # 🐳 Unified deployment process file
```

---

## 🏗️ 1. The Process Flow (Frontend & Backend)

### How it works:
1. **Frontend (Streamlit / HTML):** 
   - The user visits the web app and uploads a Black & White image (JPG/PNG).
   - Once the user clicks "Colorize", the frontend app reads the image into bytes.
   - It sends an HTTP `POST` request (Multipart Form Data) to the Backend REST API endpoint.

2. **Backend (FastAPI + Python):**
   - The FastAPI backend (running on port `8000`) receives the image bytes via the `/colorize` endpoint.
   - It processes the image (loads your `.pth` or `.h5` GAN generator model).
   - Generates the predicted colorized image tensor, converts it back into bytes.
   - Sends the newly colorized image back to the frontend as a HTTP Response.

3. **Frontend Resolution:**
   - The frontend receives the bytes response from the API, translates it into an image, and displays it beautifully on the UI for the user.

---

## 💻 2. Running Locally (Development)

To test the application on your computer:

### Step A: Start the Backend (FastAPI)
Open a new terminal and run:
```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload --port 8000
```
*Your backend API will be running at `http://localhost:8000`. You can visit `http://localhost:8000/docs` to see the auto-generated Swagger UI.*

### Step B: Start the Frontend (Streamlit)
Open another separate terminal and run:
```bash
cd frontend
pip install -r requirements.txt
streamlit run app.py
```
*Streamlit will automatically open `http://localhost:8501` in your browser.*

*(Optional Alternative)*: If you just want to use the vanilla HTML page, simply double-click `frontend/index.html` to open it in your browser. It will communicate with the backend on port 8000.

---

## 🚀 3. Deployment Generate (Docker + Render/AWS)

To easily deploy this application to production, we use **Docker**. Docker containerizes the frontend and backend so they run identically on any server.

### Option 1: Docker Compose (For easy VPS / EC2 deployment)
You can launch both the frontend and backend simultaneously using Docker Compose:
```bash
docker-compose up --build
```

### Option 2: Cloud Platform Deployment (e.g., Render, Railway, Heroku)
- **Backend**: Create a new Web Service on Render/Railway, connect your GitHub repo, point it to the `backend/` directory, and deploy it using the `Dockerfile` inside.
- **Frontend**: Create a separate Web Service pointing to the `frontend/` directory using its `Dockerfile`.
- **Linking**: Once the backend is deployed (e.g., `https://my-gan-api.onrender.com`), go into `frontend/app.py` and change the `backend_url` from `localhost:8000` to your new live backend URL!
