📚 Multi-PDF RAG Application using Streamlit
An AI-powered document Question & Answer application that allows users to upload multiple PDF files and interact with their content using Retrieval-Augmented Generation (RAG), Llama 3.3-70B, Groq API, and ChromaDB.

!Python !Streamlit !LangChain !Groq !ChromaDB !License

🔍 Project Overview

The Multi-PDF RAG Application is a Generative AI-based document Question & Answer system built using Streamlit and LangChain.

The application enables users to upload multiple PDF documents and ask questions based on their contents. Instead of relying entirely on the language model's pre-trained knowledge, the application retrieves relevant information from uploaded documents and uses it as contextual information to generate more relevant and grounded answers.

The system implements Retrieval-Augmented Generation (RAG) by combining semantic search, vector embeddings, vector database storage, and Large Language Models (LLMs).

It uses Llama 3.3-70B through the Groq API for answer generation and HuggingFace sentence-transformer embeddings for semantic document retrieval.

🎯 Project Objectives
Build an interactive AI-powered document Question & Answer system.
Enable users to upload and process multiple PDF documents.
Implement semantic search using HuggingFace embeddings.
Store and retrieve document embeddings using ChromaDB.
Integrate Llama 3.3-70B through the Groq API.
Generate context-aware answers using Retrieval-Augmented Generation.
Allow users to ask multiple questions in a single interaction.
Provide a simple and user-friendly interface using Streamlit.
🚀 Key Features
📄 Multi-PDF Upload: Upload multiple PDF documents simultaneously.
🔍 Semantic Search: Retrieve relevant document information using HuggingFace embeddings.
🧠 LLM Integration: Generate intelligent answers using Llama 3.3-70B through Groq.
🗄️ Vector Database: Store and search document embeddings using ChromaDB.
❓ Multiple Questions: Submit multiple questions at once.
⚡ Fast Inference: Utilize Groq's inference infrastructure for fast model responses.
🔗 Context-Aware Responses: Generate answers using information retrieved from uploaded documents.
🖥️ Interactive UI: Simple and clean Question → Answer interface powered by Streamlit.
🏗️ System Architecture

The application follows a Retrieval-Augmented Generation architecture.

text
             User
              |
              ▼
      Streamlit Interface
              |
              ▼
        Upload PDF Files
              |
              ▼
       PDF Document Loader
      (UnstructuredPDFLoader)
              |
              ▼
       Text Extraction
              |
              ▼
       Text Chunking
              |
              ▼
     HuggingFace Embeddings
       (all-MiniLM-L6-v2)
              |
              ▼
        ChromaDB Storage
              |
              ▼
        User Questions
              |
              ▼
       Semantic Retrieval
              |
              ▼
     Relevant Document Chunks
              |
              ▼
       Llama 3.3-70B (Groq)
              |
              ▼
       Contextual Answers
              |
              ▼
       Streamlit Interface

🧠 How Retrieval-Augmented Generation (RAG) Works

The application uses a RAG pipeline to retrieve relevant information from uploaded documents before generating answers.

1. Document Upload

Users upload one or more PDF files through the Streamlit interface.

2. PDF Processing

Uploaded documents are loaded using LangChain's UnstructuredPDFLoader.

The extracted text is processed and divided into smaller chunks to make retrieval more efficient.

3. Text Embeddings

Each text chunk is converted into a numerical vector representation using the HuggingFace embedding model:

all-MiniLM-L6-v2

These embeddings capture the semantic meaning of the document content.

4. Vector Storage

The generated embeddings are stored in ChromaDB, which acts as the vector database.

This enables efficient similarity-based retrieval of relevant document sections.

5. Semantic Retrieval

When users submit questions, the application converts the queries into embeddings and searches ChromaDB for semantically relevant document chunks.

6. LLM-Based Answer Generation

The retrieved document context and user questions are passed to Llama 3.3-70B through the Groq API.

The model uses the retrieved context to generate relevant answers.

7. Answer Presentation

The generated responses are displayed through the Streamlit interface in a structured Question → Answer format.

📁 Project Structure
text
Multi-PDF-RAG-Streamlit/
│
├── app.py                  # Streamlit application and user interface
│
├── rag_utility.py          # PDF processing and RAG pipeline logic
│
├── requirements.txt        # Python dependencies
│
├── env_template.txt        # Environment variable template
│
├── .gitignore              # Files excluded from version control
│
├── LICENSE                 # MIT License
│
└── README.md               # Project documentation

🛠️ Tech Stack
Technology	Purpose
Python	Core programming language
Streamlit	Interactive web application interface
LangChain	RAG pipeline and document processing
Llama 3.3-70B	Large Language Model for answer generation
Groq API	LLM inference
HuggingFace	Text embedding generation
all-MiniLM-L6-v2	Sentence embedding model
ChromaDB	Vector database and similarity search
Unstructured	PDF document loading and extraction
⚙️ Installation & Setup

Follow the instructions below to run the project locally.

Prerequisites

Make sure you have the following installed:

Python 3.10 or compatible version
pip package manager
Git
Groq API key
Step 1: Clone the Repository
bash
git clone https://github.com/amansah23/Multi-Pdf-RAG


Navigate to the project directory:

bash
cd Multi-PDF-RAG-Streamlit

Step 2: Create a Virtual Environment

Using Conda:

bash
conda create -n rag python=3.10
conda activate rag


Alternatively, using Python's built-in virtual environment:

bash
python -m venv venv


Activate the environment:

Windows:

bash
venv\Scripts\activate


macOS / Linux:

bash
source venv/bin/activate

Step 3: Install Dependencies

Install the required Python packages:

bash
pip install -r requirements.txt

Step 4: Configure Environment Variables

Create a .env file in the root directory of the project.

Add your Groq API key:

env
GROQ_API_KEY=your_groq_api_key_here


You can refer to env_template.txt for the required environment variable configuration.

Important: Never upload your actual API key or .env file to GitHub. Keep sensitive credentials private.

Step 5: Run the Application

Start the Streamlit application:

bash
streamlit run app.py


The application will be available through the local URL displayed in your terminal.

🧪 Example Usage

Once the application is running:

Open the Streamlit application in your browser.
Upload one or more PDF documents.
Allow the application to process the uploaded documents.
Enter questions related to the uploaded PDFs.
Submit multiple questions, with one question per line.
View the generated answers based on the retrieved document context.
Example Questions
text
What is an ecosystem?

What are the different types of ecosystems?

What are the major characteristics of an ecosystem?

What are the forerunners of Evo-Devo?

Expected Workflow
text
Upload PDFs
    |
    ▼
Process Documents
    |
    ▼
Enter Questions
    |
    ▼
Retrieve Relevant Context
    |
    ▼
Generate AI Answers
    |
    ▼
Display Question & Answer Results

🌍 Deployment Possibilities

The application can be adapted for deployment on several platforms:

Streamlit Community Cloud: Deploy the Streamlit application online.
Docker: Containerize the application for portable deployment.
AWS: Host the application using cloud infrastructure.
Google Cloud Platform: Deploy using cloud computing services.
Microsoft Azure: Host the application using Azure services.

Deployment requires configuring the necessary API credentials and application dependencies securely.

🔐 Security Considerations
Store API keys in environment variables.
Never commit .env files containing sensitive credentials.
Add .env and other secret files to .gitignore.
Avoid exposing API credentials in source code or public repositories.
Review uploaded documents before processing sensitive information.
📚 Learning Outcomes

This project demonstrates practical implementation of several Generative AI and software development concepts:

Understanding Retrieval-Augmented Generation (RAG).
Building document-based Question & Answer systems.
Working with Large Language Models.
Integrating LLMs using external APIs.
Implementing semantic search using vector embeddings.
Working with vector databases such as ChromaDB.
Processing and extracting information from PDF documents.
Building interactive applications using Streamlit.
Developing AI workflows using LangChain.
Managing environment variables and API credentials.
🔮 Future Enhancements

Potential improvements that can make the application more powerful include:

Adding conversation history and multi-turn interactions.
Displaying source document references for generated answers.
Supporting additional document formats such as DOCX and TXT.
Implementing document-specific filtering.
Adding support for multiple LLM providers.
Improving retrieval accuracy using reranking techniques.
Introducing persistent vector storage.
Adding user authentication and session management.
Deploying the application as a publicly accessible web application.
📜 License

This project is licensed under the MIT License.

See the LICENSE file for additional information.

🙌 Acknowledgements

Special thanks to the open-source technologies and platforms that make this project possible:

Streamlit
LangChain
Groq
HuggingFace
ChromaDB
👨‍💻 Author

Aman Kumar Sah

GitHub: https://www.github.com/amansah23
LinkedIn: https://www.linkedin.com/in/amansah23

This project is developed for educational, learning, and portfolio demonstration purposes.