# Chatbot with Llama 3.2

A Streamlit chat app backed by Llama 3.2 on [Together AI](https://together.ai/), with two modes:

- **Ask Anything:** a general chat with conversation history.
- **Chat with your document:** upload a PDF or text file and ask questions about its content.

Built with Python, Streamlit, LangChain and Together AI.

## How document chat works

1. The uploaded file is read (`pypdf` for PDFs) and split into overlapping chunks with LangChain's `RecursiveCharacterTextSplitter`.
2. The chunks are passed to the model as context, with an instruction to answer only from that context.
3. Chat history is kept in Streamlit session state, so follow-up questions work.

## Run it locally

Needs Python 3.10 or newer and a free [Together AI](https://together.ai/) API key.

```bash
git clone https://github.com/impuneeth/chatbot-llama.git
cd chatbot-llama
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Add your API key to `.streamlit/secrets.toml` (this file is git-ignored, so the key never gets committed):

```toml
api_key = "your-together-ai-key"
```

Start the app:

```bash
streamlit run Home.py
```

Then open http://localhost:8501.

## Project structure

```
Home.py               # landing page
pages/Chat.py         # general chat
pages/docChat.py      # chat with an uploaded document
helpers/sidebar.py    # file upload and text extraction
helpers/initialiseApp.py  # session state setup and reset
.streamlit/config.toml    # theme and server settings
```

## Possible next steps

- Retrieve only the most relevant chunks with embeddings and a vector store, so large documents fit the model's context.
- Add automated tests for text extraction and chunking.

## Author

Srinivas Punith V K · [LinkedIn](https://www.linkedin.com/in/iampuneeth)
