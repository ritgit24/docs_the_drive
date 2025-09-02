# Setup Instructions

This guide explains how to set up the **File Manager API** and the **Frontend UI** from scratch.

---

## 1. Prerequisites
- **Python 3.10+**
- **pip** (Python package manager)
- **Node.js 18+ & npm / yarn** (for frontend)
- **AWS account** with an **S3 bucket** created
- **Git** (for version control)

---

## 2. Running the Backend (FastAPI) locally

### Clone the repo and start the server
```bash
git clone https://github.com/ritgit24/the_drive_final.git
cd backend-dev
uvicorn main:app --reload --port 8001
``` 
## 3. Running the AI pipeline locally

### 1. Clone & Install

```bash
git clone https://github.com/naina-bhalla/TheDrive.git
cd backend
poetry install
```

### 2. Download Model Weights

First run will auto-download HuggingFace models. For faster downloads:

```bash
poetry add hf_xet
```

### 3. Run Backend

```bash
poetry run uvicorn app.main:app --reload
```

Or docker 

```bash
docker build -t thedrive-backend .
docker run -p 8000:8000 thedrive-backend
```

### 4. Access API

Open Swagger UI → [http://127.0.0.1:8000/docs](http://127.0.0.1:8000/docs)

## 4. Running the Frontend Locally

### Clon the repo, intsall dependencies and start the devlopment server.
```bash
git clone https://github.com/ritgit24/the_drive_final.git
cd frontend
npm install
npm run dev
```

