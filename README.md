# 📊 AI Financial Assistant

An AI-powered financial analysis assistant that uses **Retrieval-Augmented Generation (RAG)**, **Google Gemini API**, **FAISS**, **Role-Based Access Control (RBAC)**, and **Gradio** to answer natural-language questions from financial reports.

---

## 🚀 Key Features

- 📄 **Financial PDF Ingestion** – Process financial reports in PDF format.
- 📊 **Financial Table Extraction** – Extract financial tables from reports.
- 📑 **Excel Export** – Store extracted financial data in Excel format.
- ✂️ **Text Chunking** – Divide financial documents into searchable chunks.
- 🧠 **Sentence Transformer Embeddings** – Convert document chunks into vector representations.
- 🔎 **FAISS Semantic Search** – Retrieve the most relevant financial information.
- 🤖 **RAG-based Question Answering** – Combine retrieved context with Gemini.
- ✨ **Google Gemini API** – Generate natural-language financial responses.
- 🔐 **Role-Based Access Control** – Restrict information according to user roles.
- 📝 **Feedback Collection** – Store user feedback for evaluation and future improvement.
- 🖥️ **Gradio Interface** – Provide an interactive web-based experience.

---

# 🏗️ System Architecture

```text
                         Financial Report (PDF)
                                  │
                                  ▼
                         PDF Text Extraction
                                  │
                                  ▼
                    Financial Data & Table Extraction
                                  │
                                  ▼
                           Text Chunking
                                  │
                                  ▼
                    Sentence Transformer Embeddings
                                  │
                                  ▼
                         FAISS Vector Index
                                  │
                    ┌─────────────┴─────────────┐
                    │                           │
                    ▼                           │
               User Query                      │
                    │                           │
                    ▼                           │
              Query Embedding                  │
                    │                           │
                    ▼                           │
            Semantic Similarity Search ◄───────┘
                    │
                    ▼
              Relevant Context
                    │
                    ▼
             Google Gemini API
                    │
                    ▼
              RBAC Validation
                    │
                    ▼
              Final AI Response
                    │
                    ▼
             User Feedback
                    │
                    ▼
             feedback.json
```

---

# 📂 Repository Structure

```text
AI-Financial-Assistant-model--/
│
├── AiFinancialAssistant.ipynb
├── LICENSE
├── README.md
├── annual_report.pdf
├── chunks.json
├── feedback.json
├── financial_data.xlsx
├── financial_index.faiss
├── requirements.txt
└── sample_questions.txt
```

---

# 🛠️ Technology Stack

| Technology | Role in the Project |
|------------|---------------------|
| **Python 3.12** | Core programming language |
| **Google Gemini API** | AI response generation |
| **Sentence Transformers** | Text embedding generation |
| **FAISS** | Vector similarity search |
| **pdfplumber** | PDF text and table extraction |
| **Pandas** | Financial data processing |
| **NumPy** | Numerical operations |
| **OpenPyXL** | Excel file creation |
| **Gradio** | Interactive web interface |

---

# 🔄 How the System Works

## 1. 📄 Document Ingestion

The system takes a financial annual report in PDF format and extracts its contents using `pdfplumber`.

```text
Annual Report PDF
        ↓
PDF Text Extraction
        ↓
Extracted Financial Information
```

---

## 2. 📊 Financial Data Processing

Financial tables are extracted from the report and processed using Pandas.

The extracted information is saved as:

```text
financial_data.xlsx
```

This provides a structured representation of important financial data.

---

## 3. 🧩 Knowledge Preparation

The extracted report text is divided into smaller chunks.

Each chunk is converted into an embedding using a Sentence Transformer model.

```text
Financial Report
      ↓
Text Chunks
      ↓
Embeddings
      ↓
FAISS Index
```

The processed chunks are stored in:

```text
chunks.json
```

and the vector index is stored in:

```text
financial_index.faiss
```

---

## 4. 🔎 Query Processing

When a user asks a question, the question is also converted into an embedding.

FAISS then searches for the most semantically relevant chunks from the financial report.

```text
User Question
      ↓
Question Embedding
      ↓
FAISS Search
      ↓
Relevant Document Chunks
```

---

## 5. 🤖 AI Response Generation

The retrieved financial context is provided to the Google Gemini API along with the user's question.

Gemini then generates a natural-language response based on the retrieved information.

```text
User Question
      +
Retrieved Financial Context
      ↓
Google Gemini API
      ↓
Generated Answer
```

This approach follows a **Retrieval-Augmented Generation (RAG)** architecture.

---

# 🔐 Role-Based Access Control

The assistant supports different levels of access depending on the user's role.

| Role | Access Level |
|------|--------------|
| 👔 **CEO** | Full financial access |
| 💻 **CTO** | General financial information with restricted sensitive executive information |
| 🎓 **Intern** | Limited public financial information |

---

## 👔 CEO

The CEO role has the highest level of access.

### Example information

- Total Revenue
- Net Income
- Executive Compensation
- Cash Holdings
- Acquisitions
- Other available financial information

---

## 💻 CTO

The CTO can access general financial information but has restrictions on sensitive executive information.

### Allowed

- Revenue
- Net Income
- Operating Expenses
- Gross Margin
- Product Sales

### Restricted

- Executive Compensation
- Salary
- Headcount

---

## 🎓 Intern

The Intern role has limited access to financial information.

### Allowed

- Revenue
- Gross Margin
- Product Sales

### Restricted

- Executive Information
- Salary
- Headcount
- Cash Holdings
- Investments
- Acquisitions

---

# 📝 Feedback Mechanism

The application allows users to provide feedback on generated responses.

Feedback is stored in:

```text
feedback.json
```

The feedback data can be used to:

- Evaluate answer quality
- Identify problematic responses
- Understand user satisfaction
- Improve prompts and retrieval strategies
- Guide future development

The current implementation focuses on **feedback collection and evaluation**, rather than automatically retraining the model.

---

# 💻 Installation

## 1. Clone the Repository

```bash
git clone https://github.com/DJDas-5/AI-Financial-Assistant-model--.git
```

Move into the project directory:

```bash
cd AI-Financial-Assistant-model--
```

---

## 2. Install Dependencies

```bash
pip install -r requirements.txt
```

The project requires:

```text
google-genai
sentence-transformers
faiss-cpu
numpy
pandas
pdfplumber
openpyxl
gradio
scikit-learn
```

---

# 🔑 Google Gemini API Configuration

The project uses the Google Gemini API for generating responses.

Inside the notebook, locate:

```python
api_key = "YOUR_API_KEY"
```

Replace the placeholder with your own Gemini API key.

### ⚠️ Security Note

Do not commit your actual API key to GitHub.

For a production deployment, environment variables or a dedicated secrets manager should be used.

---

# ▶️ Running the Application

The main implementation is available in:

```text
AiFinancialAssistant.ipynb
```

Open the notebook using:

- Jupyter Notebook
- JupyterLab
- VS Code
- Google Colab

Run the notebook cells in sequence.

The application will process the financial report, build the searchable knowledge base, initialize the Gemini API, and launch the Gradio interface.

---

# 💬 Sample Questions

## 👔 CEO

```text
What was Apple's total revenue?
```

```text
What was Apple's executive compensation?
```

```text
How much cash did Apple have?
```

---

## 💻 CTO

```text
What was Apple's net income?
```

```text
What were Apple's operating expenses?
```

---

## 🎓 Intern

```text
What was Apple's gross margin?
```

```text
What were Apple's product sales?
```

Questions involving restricted information are blocked according to the selected role.

---

# 📊 Generated Artifacts

| File | Description |
|------|-------------|
| `chunks.json` | Processed document chunks |
| `financial_index.faiss` | FAISS vector index |
| `financial_data.xlsx` | Extracted financial tables |
| `feedback.json` | Stored user feedback |

These artifacts allow the processed financial report to be reused without rebuilding every component from scratch for each query.

---

# 🎯 Project Workflow at a Glance

```text
          ┌─────────────────────┐
          │   Financial PDF     │
          └──────────┬──────────┘
                     ↓
          ┌─────────────────────┐
          │  Document Processing │
          └──────────┬──────────┘
                     ↓
          ┌─────────────────────┐
          │  Chunks + Embeddings │
          └──────────┬──────────┘
                     ↓
          ┌─────────────────────┐
          │    FAISS Index      │
          └──────────┬──────────┘
                     ↓
               User Question
                     ↓
          ┌─────────────────────┐
          │ Semantic Retrieval  │
          └──────────┬──────────┘
                     ↓
          ┌─────────────────────┐
          │ Retrieved Context   │
          └──────────┬──────────┘
                     ↓
          ┌─────────────────────┐
          │    Gemini LLM       │
          └──────────┬──────────┘
                     ↓
          ┌─────────────────────┐
          │    RBAC Check       │
          └──────────┬──────────┘
                     ↓
              Final Response
                     ↓
               User Feedback
```

---

# 🖼️ Demo

## 🏠 Home Page

<img width="1395" height="819" alt="AI Financial Assistant Home Page" src="https://github.com/user-attachments/assets/5c36390a-3737-48e6-928d-ca48571490f4" />

---

## 👔 CEO Query

<img width="1374" height="600" alt="CEO financial query" src="https://github.com/user-attachments/assets/7dbaf76a-bb4c-46ea-a8e7-567b3f47db6f" />

---

## 🔐 RBAC Demonstration

<img width="1367" height="577" alt="RBAC demonstration" src="https://github.com/user-attachments/assets/0e1ea578-cdd3-4722-9121-d848ce982585" />

---

## 📝 Feedback

<img width="1330" height="597" alt="Feedback interface" src="https://github.com/user-attachments/assets/8d9fc6e6-a6e0-49f8-b423-b43bc86d2817" />

---

# 📈 Potential Applications

This architecture can be extended to several financial and business intelligence use cases:

- Financial report analysis
- Corporate document search
- Business intelligence assistants
- Investor research
- Financial question answering
- Management reporting
- Enterprise knowledge assistants

---

# 🔮 Future Improvements

### 🧠 Conversation Memory
Maintain previous conversation context to support follow-up questions.

### ☁️ Scalable Vector Database
Replace the local FAISS index with a cloud vector database such as Pinecone for larger deployments.

### 🔐 Authentication
Add user authentication and automatically assign permissions based on authenticated user roles.

### ⚡ Streaming Responses
Stream Gemini responses progressively for a more responsive interface.

### 🏷️ Metadata-Based RBAC
Attach access-control metadata to document chunks and filter unauthorized information before retrieval.

### 📚 Multi-Document Support
Support multiple companies, annual reports, and financial years within the same knowledge base.

### 🛡️ Prompt Injection Protection
Add stronger protection against malicious instructions contained within uploaded or retrieved documents.

---

# ⚠️ Current Limitations

This project is currently a prototype demonstrating the core financial RAG workflow.

Some areas that could be strengthened for production deployment include:

- Enterprise authentication
- Fine-grained metadata-based authorization
- Scalable cloud vector storage
- Multi-document management
- Automated feedback-driven optimization
- Production-grade monitoring and logging

---

# 📚 Data Source

The example project uses a publicly available Apple Inc. annual financial report as its financial data source.

No confidential or proprietary company information is required for the demonstration.

---

# 👨‍💻 Author

**Divya Jyoti Das**

Machine Learning & AI Enthusiast  
Python • Deep Learning • NLP • Generative AI

**GitHub:** [DJDas-5](https://github.com/DJDas-5)

---

# 📜 License

This project is licensed under the **MIT License**.

See the `LICENSE` file for more information.

---

## ⭐ If you find this project useful

Feel free to explore the repository, experiment with the financial assistant, and build upon the RAG architecture for other document-based AI applications.
