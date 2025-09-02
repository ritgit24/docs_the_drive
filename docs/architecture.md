# *BACKEND*

The backend is mainly divided into 2 services , one manages recieving and answering the AI queries regarding a document when prompted by a user while the other provides APIs to manage files and folders in an Amazon S3 bucket.
It supports listing files, uploading, deleting, creating folders, generating presigned URLs, and integrates seamlessly with the frontend.

## AI Integration
## Features

- **Multi-Format Ingestion:**
   - Supports: `.pdf`, `.docx`, `.txt`, `.pptx`, `.csv`, `.xlsx`, `.jpg`, `.png`
   - Extracts structured text, tables, and OCR automatically
- **Semantic Chat:**
   - Ask questions about your drive, folders, or specific files
- **Highlight Explain:**
   - Select text, table ranges, or image regions for instant explanations
- **Semantic Search:**
   - Retrieve relevant passages using embeddings
- **Citations:**
   - Contextual answers always include references
- **Table Metrics:**
   - Aggregations (sum, mean, min, max, count) over table cell ranges
- **Image OCR:**
   - Describe and extract text from image regions
- **End-to-End Encryption:**
   - Files encrypted at rest and in transit
- **User Isolation:**
   - Each user has their own encrypted store
- **Access Control Agents:**
   - Per-folder/file delegation

---

## Backend Structure

```
backend/
├── Dockerfile
├── poetry.lock
├── pyproject.toml
├── README.md
├── requirements.txt
├── app/
│   ├── main.py
│   ├── config/
│   │   └── llm_config.py
│   ├── parsers/
│   │   ├── docx_parser.py
│   │   ├── image_ocr.py
│   │   ├── pdf_parser.py
│   │   ├── pptx_parser.py
│   │   ├── table_parser.py
│   │   └── text_parser.py
│   ├── routers/
│   │   ├── chat.py
│   │   ├── graph.py
│   │   ├── highlight.py
│   │   ├── ingest.py
│   │   ├── search.py
│   ├── services/
│   │   ├── chat.py
│   │   ├── embeddings.py
│   │   ├── graph.py
│   │   ├── highlight.py
│   │   ├── indexer.py
│   │   ├── llm.py
│   │   ├── rag.py
│   │   ├── store.py
│   ├── utils/
│   │   ├── auth.py
│   │   ├── crypto.py
│   │   └── paths.py
├── data/
│   └── <user_id>/
│       ├── faiss.index
│       ├── metadata.json
│       └── vectors.npy
├── storage/
│   └── <user_id>/
│       ├── files/
│       ├── index/
│       └── meta/
│           └── chunks.json
└── tests/
      └── test_health.py
```

---

## Backend Stack

- **FastAPI** – REST API layer
- **SentenceTransformers** – Embeddings (`all-MiniLM-L6-v2`)
- **FAISS** – Vector search index
- **HuggingFace Transformers** – Local LLM (default: `OPT-1.3B`, pluggable)
- **Dockerized** – Ready for deployment

---

## Architecture

```
               ┌───────────────┐
               │    Frontend   │
               │  (Web/Mobile) │
               └───────┬───────┘
                           │ REST/WS
      ┌─────────────┴─────────────┐
      │           FastAPI         │
      │ Routers: ingest, chat,    │
      │ highlight                 │
      └───────┬─────────┬─────────┘
                  │         │
         ┌─────┘         └─────┐
         ▼                     ▼
 ┌───────────────┐     ┌───────────────┐
 │   Storage     │     │   Indexing    │
 │ user_files/   │     │  FAISS + Meta │
 │  (encrypted)  │     │ chunked embs  │
 └───────────────┘     └───────────────┘
            │                     │
            ▼                     ▼
 ┌──────────────────┐   ┌─────────────────┐
 │   Crypto Layer   │   │  Embeddings LLM │
 │ AES-GCM, per-user│   │ HuggingFace/OPT │
 └──────────────────┘   └─────────────────┘
```

---

## API Endpoints

- **File Ingest** – `POST /ingest/upload`: Uploads, encrypts, chunks, embeds, and indexes a file.
- **Chat** – `POST /chat/query`: Ask questions across drive/folder/file scope.
- **Highlight Explain** – `POST /highlight/explain_text`: Explain selected text or span inside a document.
- **Table Metrics** – `POST /highlight/table_metrics`: Run aggregations (sum, mean, min, max, count) over selected cell ranges.
- **Describe Image** – `POST /highlight/describe_image`: OCR a specific region (bbox) from an image.
- **Semantic Search** – `GET /search?q=...`: Retrieve relevant passages using embeddings.

---

## Testing

- `pytest` suite covers API endpoints + ingestion pipeline
- `test_health.py` → integration smoke tests
- Swagger UI available for manual endpoint testing

---

## Security Deep Dive

- **File Encryption:** Each file encrypted client-side (AES-GCM)
- **User Isolation:** All files & indexes under `storage/<user_id>/` and `data/<user_id>/`
- **Key Management:** User keys derived and stored securely (planned vault integration)
- **Future Roadmap:** Zero-Knowledge Proof authentication + delegated AI agents

---

## Quickstart Demo for just backend

This script demonstrates uploading a file and querying it in one go.

```python
import requests

BASE_URL = "http://127.0.0.1:8000"

# 1. Upload a test file
file_path = "test_document.txt"
with open(file_path, "rb") as f:
      files = {"file": (file_path, f)}
      response = requests.post(f"{BASE_URL}/ingest/upload", files=files)
      if response.status_code == 200:
            print("File uploaded successfully")
      else:
            print("Upload failed:", response.text)

# 2. Query the uploaded file
query_payload = {
      "query": "Summarize the main points of the document",
      "scope": "drive"
}
response = requests.post(f"{BASE_URL}/chat/query", json=query_payload)
if response.status_code == 200:
      answer = response.json().get("answer")
      print("\nQuery Result:")
      print(answer)
else:
      print("Query failed:", response.text)
```

**Instructions:**
1. Ensure the backend is running:
      ```bash
      poetry run uvicorn app.main:app --reload
      ```
2. Place a sample file `test_document.txt` in the same folder.
3. Run the script:
      ```bash
      python quickstart_demo.py
      ```
4. You should see the upload confirmation and AI-generated response from your document.

---

# S3 setup

### Setup & Configuration

Framework: FastAPI

Cloud Storage: Amazon S3

Client SDK: boto3

### Environment Variables
```bash
Variable	            Description
AWS_ACCESS_KEY_ID	    AWS access key
AWS_SECRET_ACCESS_KEY	    AWS secret access key
S3_BUCKET_NAME   	    Name of the target S3 bucket
S3_REGION	           AWS region (default: "eu-north-1")

```


## Error Handling

If S3 client initialization fails : returns 500 with "S3 client not initialized".

Any AWS ClientError (permissions, missing bucket, invalid key) → 500 Internal Server Error with details.


# *FRONTEND*

# Imports & Dependencies

### UI & State Management

- useState, useEffect → React hooks for state & lifecycle.
- motion (from framer-motion) → animations (not yet applied but imported).
- Inter, Roboto (from next/font/google) → custom fonts.
- Icons (from lucide-react)
- Search, Upload, FolderPlus, HardDrive, Loader2, Folder → icons for UI buttons and indicators.

### Custom Components

- InputModal → a modal for entering folder names.
- FolderTree → displays folder hierarchy in the sidebar.
- FileGrid → grid layout for files and folders.
- AIQueryBox → modal for previewing a file and asking AI queries.

### Backend Configuration
const BACKEND_URL = "http://127.0.0.1:8001";  

File manager backend (for storage operations)

const AI_BACKEND_URL = "http://127.0.0.1:8000"; 


### Two separate services are used:

File Backend (8001) → handles file storage (upload, delete, list, presigned URLs).

AI Backend (8000) → processes AI queries on files.

## Interfaces

### FileItem

Represents a file stored in S3:

``` bash
interface FileItem {
  key: string;            // unique identifier (S3 key)
  name: string;           // file name
  size: number;           // file size in bytes
  lastModified: Date;     // timestamp of last modification
  contentType: string;    // MIME type (e.g. "text/plain", "image/png")
  url?: string;           // presigned download URL
  textContent?: string;   // extracted text (for previews)
}

```
### FolderItem

Represents a folder in S3:

``` bash
interface FolderItem {
  key: string;   // full path (e.g. "root/docs/")
  name: string;  // display name (e.g. "docs")
}

```

| State        | Type                         | Purpose                                            |
|--------------|------------------------------|----------------------------------------------------|
| `items`      | `(FileItem \| FolderItem)[]` | List of files and folders in the current directory |
| `activePath` | `string`                     | Current directory path (default: `"root/"`)        |
| `isLoading`  | `boolean`                    | Global loading indicator                           |
| `previewFile`| `FileItem \| null`           | The file currently opened in preview/AI query mode |
| `modalOpen`  | `boolean`                    | Whether the "New Folder" modal is open             |
| `totalStorage`| `number`                    | Used storage in bytes (from backend)               |
| `aiQuery`    | `string`                     | AI query text entered by user                      |
| `aiAnswer`   | `string \| null`             | AI’s response to the query                         |
| `aiLoading`  | `boolean`                    | Whether an AI request is in progress

# Functions & Backend Routes

- Fetch S3 Content

const fetchS3Content = async () => {
  const response = await fetch(`${BACKEND_URL}/list?prefix=${activePath}`);
}


Calls GET /list?prefix=<path>

Returns:

```bash
{
  "files": [{ "key": "...", "name": "...", "size": ..., "lastModified": "...", "contentType": "..." }],
  "folders": [{ "key": "...", "name": "..." }],
  "totalStorage": 1234567
}

```
Updates items and totalStorage.

Triggered by : useEffect when activePath changes.

- Add Folder

const handleAddFolder = async (folderName: string) => {
  await fetch(`${BACKEND_URL}/create-folder`, {
    method: "POST",
    body: JSON.stringify({ path: `${activePath}${folderName}/` }),
  });
}


Calls POST /create-folder

Request body:
``` bash
{ "path": "root/newFolder/" }
```

Creates a new folder under current activePath.

Triggered by: InputModal submission.

- Upload Files

const handleUpload = async (e: React.ChangeEvent<HTMLInputElement>) => {
  const formData = new FormData();
  formData.append("path", activePath);
  uploadedFiles.forEach((file) => formData.append("files", file));
  await fetch(`${BACKEND_URL}/upload`, { method: "POST", body: formData });
}


Calls POST /upload

Multipart FormData:

path = root/docs/
files = <file1>, <file2>, ...


Uploads files into the active directory.

Triggered by: File input (<input type="file" multiple />).

- Delete File

const handleDeleteFile = async (file: FileItem) => {
  await fetch(`${BACKEND_URL}/delete?key=${file.key}`, { method: "DELETE" });
}


Calls DELETE /delete?key=<fileKey>

Deletes the selected file from storage.

Triggered by: Delete button inside AIQueryBox.

- Preview File

const handleFileClick = async (file: FileItem) => {
  const res = await fetch(`${BACKEND_URL}/presigned-url?key=${file.key}`);
}


Calls GET /presigned-url?key=<fileKey>

Backend returns:

{ "url": "https://s3.amazonaws.com/...signed_url..." }


If contentType is text/plain, it fetches the file and loads its text content into previewFile.

Triggered by: Clicking a file in FileGrid.

- AI Query

const handleAiQuery = async () => {
  const res = await fetch(`${AI_BACKEND_URL}/chat/query`, {
    method: "POST",
    body: JSON.stringify({
      q: aiQuery,
      scope: "drive",
      file_id: previewFile.key,
      use_llm: true
    }),
  });
}


Calls POST /chat/query

Request body:

```bash
{
  "q": "Summarize this document",
  "scope": "drive",
  "file_id": "root/docs/file.txt",
  "use_llm": true
}
```

Response:

```bash
{ "answer": "This document is about..." }

```
