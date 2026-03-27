# Math-Teaching-Chatbot-System-Workflow-n8n
Collect All workflow n8n using in the Math teaching chatbot system project
1. Hint Generation Workflow: Automatically generates context-aware hints to assist users during problem-solving.
2. Math Chatbot (Exercise Mode): Provides guided assistance and step-by-step help for exercises within the course system.
3. Math Chatbot (Theory Mode): Handles theoretical questions and external math problems not found within the core curriculum.
4. RAG Embedding Pipeline: Manages the ingestion and embedding of documents into a vector database to power Retrieval-Augmented Generation.

---

# 🚀 n8n Docker Setup & Update Guide

A comprehensive guide for installing and updating n8n using Docker, including common troubleshooting fixes.

---

## 📥 1. Installation

### Method A: Docker Run (Quick Start)
Use this command to create a new n8n container with persistent storage and the "Secure Cookie" fix enabled.

```bash
docker run -d \
  --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  -e N8N_SECURE_COOKIE=false \
  --restart always \
  n8nio/n8n:latest
  ```
## 🔄 2. How to Update n8n

To update to the latest version without losing your workflows or user data:
If using Docker Run:
    1. Pull the latest image:

   ```bash
   docker pull n8nio/n8n:latest
   ```

   2. Stop and Remove the old container:
    ```
    docker stop n8n
    docker rm n8n
    ```
      ```
   4. Run the container again:
    (Repeat the command from Method A. Ensure the volume name n8n_data is exactly the same).
      
    
  

    
