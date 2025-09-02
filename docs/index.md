# *Store and Ask!*
## File Manager with AI Query

## Overview
**Store and Ask!** is a full-stack project that combines **cloud storage** with **AI-powered queries**.  
Users can upload, organize, preview, and query their files — all from an intuitive web interface.  

This project integrates:
- **File Management** → Upload, delete, preview, organize files in S3.  
- **AI Queries** → Ask questions about stored documents and get instant answers.  
- **Modern UI** → Next.js + Tailwind frontend for a seamless experience.  
- **Secure Backend** → FastAPI services with AWS S3 integration.  

## Features
- Upload and manage files/folders in S3  
- Preview files in the browser  
- Ask AI to summarize or extract insights from files  
- Real-time storage usage updates  
- Simple and responsive UI  

---

<!-- ## Project Architecture
The project consists of two main services:

1. **File Manager Service**  
   - Built with FastAPI + boto3  
   - Handles listing, uploading, deleting, and previewing files  

2. **AI Query Service**  
   - Exposes `/chat/query` endpoint  
   - Uses AI models to answer questions about files  

Both services connect with the **Next.js frontend**. -->

## Documentation Sections
- [Setup Instructions](./setup.md)  
- [System Architecture](./architecture.md)  
- [User Interface](./ui.md)  
- [API Reference](./api.md)  
- [Workflows](./workflows.md)  

---

