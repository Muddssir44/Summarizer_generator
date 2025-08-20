# Sea Lion Academic Summarizer & Generator

A smart web application that combines AI-powered text summarization with a knowledge base generator. Think of it as your personal research assistant that can read articles, summarize them, and then answer questions based on what it learned.

## What This App Does

### 🎯 **Summarizer** - Turn Long Articles into Smart Summaries
- **URL Summarization**: Paste any article URL and get an intelligent summary
- **File Upload**: Upload PDF or TXT files for instant summarization
- **Text Input**: Paste raw text directly for quick summaries
- **Smart Chunking**: Uses advanced AI to select the most relevant parts of your text
- **Academic Style**: Generates structured summaries with clear sections (Background, Methods, Results, etc.)

### 🧠 **Generator** - Ask Questions About Your Knowledge Base
- **RAG-Powered**: Retrieves relevant information from your stored documents
- **Smart Context**: Finds the most relevant passages to answer your questions
- **Source Tracking**: Always shows you where the information came from
- **Customizable**: Adjust how creative or precise the AI responses should be

## How It Works

1. **Ingest**: The app processes your text/URLs/PDFs and breaks them into smart chunks
2. **Embed**: Uses Hugging Face embeddings to understand the meaning of each chunk
3. **Select**: Applies MMR (Maximum Marginal Relevance) to pick the most diverse, relevant chunks
4. **Summarize**: Sea Lion AI creates structured, academic-style summaries
5. **Store**: Everything gets saved in a ChromaDB vector database for future reference
6. **Generate**: When you ask questions, it finds relevant stored information and crafts answers

## Tech Stack

- **Backend**: FastAPI (Python) with async processing
- **Frontend**: React with Tailwind CSS for a clean, modern interface
- **AI Models**: 
  - Sea Lion AI for text generation and summarization
  - Hugging Face embeddings for understanding text meaning
- **Database**: ChromaDB for vector storage and similarity search
- **Deployment**: Ready for Render.com with automatic builds

## Getting Started

### Prerequisites
- Python 3.11+
- Node.js 20+
- API keys for Sea Lion AI and Hugging Face

### Quick Setup

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd summarizer_generator-main
   ```

2. **Set up the backend**
   ```bash
   cd backend
   pip install -r requirements.txt
   ```

3. **Set up the frontend**
   ```bash
   cd ../frontend
   npm install
   ```

4. **Configure environment variables**
   Create a `.env` file in the backend directory:
   ```env
   SEA_LION_API_KEY=your_sea_lion_api_key
   HUGGINGFACE_API_TOKEN=your_huggingface_token
   SEA_LION_BASE_URL=https://api.sea-lion.ai/v1/chat/completions
   DEFAULT_SEALION_MODEL=aisingapore/Gemma-SEA-LION-v3-9B-IT
   HF_EMBED_MODEL=sentence-transformers/all-MiniLM-L6-v2
   ```

5. **Run the development servers**
   ```bash
   # Terminal 1 - Backend
   cd backend
   uvicorn app.main:app --reload
   
   # Terminal 2 - Frontend
   cd frontend
   npm run dev
   ```

6. **Open your browser**
   - Frontend: http://localhost:5173
   - Backend API: http://localhost:8000

## Usage Examples

### Summarizing an Article
1. Go to the **Summarizer** tab
2. Paste a URL (e.g., a research paper or news article)
3. Adjust the detail level (0-100%) and temperature (0-1)
4. Click "Summarize" and get a structured summary

### Building Your Knowledge Base
1. Upload multiple PDFs or paste various texts
2. Each document gets processed and stored
3. The app builds connections between related concepts

### Asking Questions
1. Go to the **Generator** tab
2. Type your question about any topic in your knowledge base
3. Get detailed answers with source citations
4. Adjust the system prompt to customize the AI's behavior

## Features

- **Smart Text Processing**: Handles URLs, PDFs, and raw text
- **Intelligent Chunking**: Breaks text into meaningful segments
- **MMR Selection**: Picks diverse, relevant text chunks
- **Vector Search**: Finds similar content quickly
- **Academic Output**: Structured summaries with proper citations
- **Source Tracking**: Always know where information comes from
- **Admin Tools**: Manage your knowledge base and collections
- **Responsive Design**: Works on desktop and mobile

## Deployment

The app is configured for easy deployment on Render.com:

1. Connect your GitHub repository
2. Render will automatically detect the configuration
3. Set your environment variables in the Render dashboard
4. Deploy with one click

The `render.yaml` file handles the build process automatically, including frontend compilation and backend setup.

## API Endpoints

- `POST /api/summarize` - Summarize text or URLs
- `POST /api/upload` - Upload and process files
- `POST /api/generate` - Generate answers using RAG
- `GET /api/debug/collections` - View knowledge base collections
- `POST /api/documents/delete` - Manage stored documents

## Contributing

This is an open-source project! Feel free to:
- Report bugs or suggest features
- Submit pull requests
- Improve the documentation
- Add new AI models or features

## License

[Add your license information here]

---

**Built with ❤️ using Sea Lion AI, Hugging Face, and modern web technologies**
