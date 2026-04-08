# 📅 AI Medical Assistant Chatbot — RAG-based Application
This project is a Medical Domain Chatbot built using Retrieval-Augmented Generation (RAG) to provide accurate, context-aware answers from user-uploaded medical documents. Instead of relying solely on a language model, the system retrieves relevant information from PDFs and uses it to generate grounded responses, reducing hallucinations.

The application supports PDF ingestion, text extraction, semantic chunking, and embedding generation using Google Generative AI embeddings. These embeddings are stored in Pinecone for efficient vector search, enabling fast and relevant document retrieval. The retrieved context is then passed to Groq’s LLaMA3-70B model via LangChain for response generation.

The backend is implemented using FastAPI with dedicated endpoints for document upload and querying, while the frontend is built with Streamlit for an interactive user experience. This project demonstrates an end-to-end RAG pipeline suitable for domain-specific AI applications like healthcare.



⚡ Quick Setup
🔧 Backend Setup (FastAPI)

cd medicalAssistant/server

# Create virtual environment
uv venv
.venv/bin/activate   # Windows: venv\Scripts\activate

# Install dependencies
uv pip install -r requirements.txt

# Set environment variables (.env)
GOOGLE_API_KEY=your_key_here
GROQ_API_KEY=your_key_here
PINECONE_API_KEY=your_key_here

# Run the server
uvicorn main:app --reload --port 8000


💻 Frontend Setup (Streamlit)

cd medicalAssistant/client

# Create virtual environment
uv venv
.venv/bin/activate   # Windows: venv\Scripts\activate

# Install dependencies
uv pip install -r requirements.txt

# Run the app
streamlit run app.py