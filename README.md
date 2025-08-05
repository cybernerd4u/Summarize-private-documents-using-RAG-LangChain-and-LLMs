
#  Summarize Private Documents using RAG, LangChain, and IBM watsonx.ai

This project leverages **Retrieval-Augmented Generation (RAG)** with **LangChain** and **IBM watsonx.ai** to intelligently summarize private PDF documents. It provides secure, local semantic search and AI-powered summarization capabilities over any directory of documents.

##  Demo

[![Watch the demo](https://img.youtube.com/vi/Ltpy_Katl80/0.jpg)](https://www.youtube.com/watch?v=Ltpy_Katl80)


---

##  Features

-  Extract content from PDFs using LangChain's document loaders
-  Embed documents locally with HuggingFace sentence transformers
-  Perform semantic search using FAISS vector store
-  Generate accurate summaries using IBM watsonx.ai Granite models
-  Summarize any number of PDFs stored in a folder (`app/docs`)
-  Works with private documents (fully offline except for LLM API)

---

##  Project Structure

```

summarizer-rag-agent/
│
├── app/
│   ├── docs/                      #  Your private PDFs go here
│   ├── retriever.py               #  Loads & embeds documents
│   ├── summarizer.py              #  LLM + RAG pipeline
│   └── utils.py                   #  Utility functions
│
├── .env                           #  Contains API key & project info
├── requirements.txt               #  Python dependencies
└── README.md                      #  You're here!

````

---

##  Setup Instructions

### 1. Clone the repository

```bash
git clone https://github.com/cybernerd4u/summarizer-rag-agent.git
cd summarizer-rag-agent
````

### 2. Create and activate a virtual environment

```bash
python -m venv venv
# Windows:
venv\Scripts\activate
# Linux/macOS:
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Add your IBM watsonx.ai credentials to `.env`

```
WATSONX_APIKEY=your_ibm_api_key
WATSONX_PROJECT_ID=your_project_id
WATSONX_URL=https://us-south.ml.cloud.ibm.com
MODEL_ID=ibm/granite-3-3b-instruct  # or any available model
```

### 5. Place your PDFs in the `/app/docs` folder

```bash
# Example
/app/docs/
├── research_paper1.pdf
├── proposal.pdf
└── contract.pdf
```

### 6. Run the summarizer

```bash
cd app
python summarizer.py
```

---

##  How It Works

1. **Document Loading** – Uses LangChain's `DirectoryLoader` and `PyPDFLoader` to extract text from each PDF.
2. **Embedding & Vector Storage** – Embeds the content using HuggingFace models and stores in FAISS for similarity search.
3. **RAG Pipeline** – Queries the document store and feeds retrieved data to IBM Watsonx LLM for summarization.

---

##  Sample Output

```bash
 Summary for Navigating_the_Complexities_of_Cyber_Thr.pdf:

This paper explores the challenges in modern cybersecurity...
```

---

##  Tech Stack

* [LangChain](https://python.langchain.com/)
* [IBM watsonx.ai](https://www.ibm.com/watsonx)
* [FAISS](https://github.com/facebookresearch/faiss)
* [Python 3.10+](https://www.python.org/)
* [HuggingFace Transformers](https://huggingface.co/)

---

##  Security & Privacy

* Your documents remain **completely local**.
* Only the final summarization query is sent to **IBM watsonx.ai**.
* Best for private, sensitive, or legal document summaries.

---

##  Future Enhancements

* [ ] Web interface using Gradio or Streamlit
* [ ] Authenticated document upload
* [ ] Chunk-level summarization
* [ ] Support for DOCX & TXT files

---

##  License

MIT License © 2025 [@cybernerd4u](https://github.com/cybernerd4u)

---

##  Contributions

PRs are welcome! If you encounter a bug or want to improve this project, feel free to fork and contribute.

---

##  Contact

 Email: [cybernerd4u@gmail.com](mailto:cybernerd4u@gmail.com)
 GitHub: [github.com/cybernerd4u](https://github.com/cybernerd4u)

````

