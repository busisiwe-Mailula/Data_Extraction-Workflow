# Document Q&A Automation with n8n

## Overview

This project is an **n8n workflow** that allows a user to upload a local document, extract its text, and use an **LLM (Large Language Model)** to answer questions based on the extracted content.

The workflow demonstrates how n8n can be used to automate a simple **document processing and AI question-answering pipeline**.

## Workflow

The workflow consists of the following main steps:

```text
Manual Trigger
      ↓
Read from File
      ↓
Extract from File
      ↓
Basic LLM Chain
      ↓
Answer
```

### 1. Manual Trigger

The workflow starts with a Manual Trigger. This allows the workflow to be executed manually during development and testing.

### 2. Read from File

The Read from File node reads the document from the local system.

The document is stored in the n8n allowed file directory:

```text
.n8n-files
```

This ensures that n8n has permission to access the document.

### 3. Extract from File

The Extract from File node extracts the text contained in the uploaded document.

This converts the document content into text that can be passed to the LLM.

### 4. Basic LLM Chain

The extracted text is provided to the Basic LLM Chain.

The LLM uses the document content as context and answers questions based on the information contained in the document.

## Purpose

The purpose of this project is to demonstrate how **workflow automation and AI can be combined** to process documents and retrieve information from them.

Instead of manually opening a document and searching through its contents, the workflow allows the document to be processed automatically and questions to be answered using an LLM.

## Technologies Used

* **n8n** – Workflow automation platform
* **LLM** – Used to understand the extracted document and generate answers
* **PDF/Word documents** – Input documents
* **GitHub** – Version control and project submission

## How to Run

### Prerequisites

Make sure you have:

* n8n installed and running
* An LLM provider/API configured in n8n
* A PDF or Word document to use as input

### Steps

1. Start n8n.
2. Open the workflow.
3. Place the document inside the n8n allowed file directory:

```text
C:\Users\ShelterBusisiweMailu\.n8n-files
```

4. Configure the **Read from File** node with the document path.
5. Execute the workflow using the **Manual Trigger**.
6. The document is read and its text is extracted.
7. The extracted text is passed to the LLM.
8. Ask a question based on the document content.
9. The LLM generates an answer using the extracted document text.

## Example

For example, if the uploaded document contains information about a company's cybersecurity challenges, a user could ask:

```text
What was the main cybersecurity problem faced by the company?
```

The LLM will use the extracted document text to generate an answer.

## Learning Outcomes

Through this project, I gained practical experience with:

* Building workflows using n8n
* Reading local files in n8n
* Extracting text from documents
* Connecting document processing with an LLM
* Passing information between workflow nodes
* Using AI to answer questions based on provided context
* Preparing an n8n workflow for version control using GitHub

Data_Extraction Workflow/
│
├── Data Extraction Workflow.json
├── Workflow.png
└── README.md
```

> **Note:** The actual PDF/Word documents used for testing are not included in the repository. The workflow should be configured to use a document stored locally in the user's `.n8n-files` directory.

## Future Improvements

Possible improvements to this workflow include:

* Supporting more document formats
* Adding a Chat Trigger for interactive questions
* Allowing users to upload documents through a web interface
* Adding conversation memory
* Using RAG (Retrieval-Augmented Generation) for larger documents
* Connecting the workflow to a vector database
* Adding error handling for invalid or unsupported files

## Conclusion

This project demonstrates a simple integration between **document processing, workflow automation, and generative AI** using n8n. It provides a foundation for building more advanced document-based AI applications.
