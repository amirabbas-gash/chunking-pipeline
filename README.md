```markdown
# Document Processing and Indexing Pipeline

This repository contains a Python-based pipeline for processing PDF documents, extracting and chunking text, generating embeddings and labels, and creating a searchable FAISS index. This is a common workflow for building a Retrieval-Augmented Generation (RAG) system.

---

## 📜 Overview

The pipeline automates the following steps:

1.  **PDF Ingestion**: Scans a directory for PDF files.
2.  **Text Extraction & Preprocessing**: Extracts text from each page and cleans it.
3.  **Semantic Chunking**: Splits text into meaningful chunks using a statistical chunker.
4.  **Content Labeling**: Assigns predefined labels to each chunk using an LLM.
5.  **Embedding Generation**: Creates vector embeddings for each chunk.
6.  **Strategic Merging**: Combines smaller chunks into larger ones, suitable for re-ranking models.
7.  **Database Storage**: Loads the processed chunks into a MongoDB collection.
8.  **Vector Indexing**: Builds a FAISS index for efficient similarity search.

---

## 📂 Project Structure



  .
  ├── pdfs/
  │   └── example\_document.pdf
  ├── chunk\_pipeline.ipynb
  ├── chunks\_output.json
  ├── cleaned\_chunks.jsonl
  ├── merged\_chunks.jsonl
  ├── my\_documents.faiss\_index
  ├── id\_mapping.json
  └── readme.md


-   **`pdfs/`**: Input directory for your PDF files.
-   **`chunk_pipeline.ipynb`**: The main Jupyter Notebook containing the entire pipeline.
-   **`chunks_output.json`**: Intermediate file storing initial processed chunks.
-   **`cleaned_chunks.jsonl`**: Intermediate file for chunks ready to be merged.
-   **`merged_chunks.jsonl`**: Intermediate file with the final, larger merged chunks.
-   **`my_documents.faiss_index`**: The final FAISS vector index.
-   **`id_mapping.json`**: Maps FAISS index entries to MongoDB document IDs.

---

## 🚀 Getting Started

### Prerequisites

-   Python 3.8+
-   Access to a MongoDB instance.
-   API key for an OpenAI-compatible large language model.

### Installation

1.  Clone the repository:
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```
2.  Install the required Python libraries:
    ```bash
    pip install pymupdf semantic-chunkers semantic-router langchain-openai numpy tiktoken pymongo faiss-cpu sentence-transformers
    ```

### Configuration

Before running the pipeline, you need to update the configuration variables within the `chunk_pipeline.ipynb` notebook:

1.  **LLM Client**: In the first code section, update the `llm_client` initialization with your API key and base URL.
2.  **Tokenizer Model**: In the merging section, set the `TOKENIZER_MODEL` variable.
3.  **MongoDB Connection**: In the data import and FAISS indexing sections, set your `MONGO_URI`, `DATABASE_NAME`, and `COLLECTION_NAME`.

### Running the Pipeline

1.  Place your PDF files into the `pdfs/` directory.
2.  Open and run the cells in the `chunk_pipeline.ipynb` notebook sequentially.

---

## ⚙️ Pipeline Stages in Detail

### 1. PDF Processing and Chunking

-   **Libraries**: `fitz` (PyMuPDF), `semantic_chunkers`
-   **Process**: The script recursively finds all PDFs in the `pdfs` directory. For each PDF, it extracts text page by page, preprocesses it to remove extra whitespace, and then uses a `StatisticalChunker` to split the text into chunks of 150-512 tokens.

### 2. Labeling and Initial Embedding

-   **Libraries**: `langchain_openai`, `semantic_router`
-   **Process**: Each text chunk is sent to an LLM (e.g., Gemini) with a prompt to assign relevant labels from a predefined list. A `HuggingFaceEncoder` (`paraphrase-multilingual-MiniLM-L12-v2`) then generates a vector embedding for the chunk. The results are saved to `chunks_output.json` to allow for easy resumption.

### 3. Strategic Merging

-   **Libraries**: `tiktoken`
-   **Process**: To create larger context windows for potential re-ranking models, the initial chunks are merged. The script groups chunks by their source document and combines them until they reach a token limit of approximately 4000. The metadata (like labels) from the smaller chunks is aggregated. The output is saved as `merged_chunks.jsonl`.

### 4. MongoDB Import

-   **Libraries**: `pymongo`
-   **Process**: The `merged_chunks.jsonl` file is loaded into a specified MongoDB collection. The script first clears the collection to prevent duplicates before inserting the new documents.

### 5. FAISS Indexing

-   **Libraries**: `faiss`, `sentence_transformers`, `numpy`
-   **Process**: The script fetches all documents from the MongoDB collection. It then uses a `SentenceTransformer` model to generate embeddings for the text of each document. These embeddings are used to build a `faiss.IndexFlatL2` index, which is saved as `my_documents.faiss_index`. A corresponding `id_mapping.json` file is also created to link the FAISS index IDs back to the MongoDB document `_id`s.
````
