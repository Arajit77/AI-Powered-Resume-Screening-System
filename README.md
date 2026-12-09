# 🤖 AI Screening Resume Analyzer

An AI-powered resume analysis application built with **Python, Streamlit, Hugging Face, and PyPDF2**. The application helps users analyze resumes, extract relevant skills, and compare candidate profiles against job descriptions.

## 📌 Project Overview

Recruiters may need to review many resumes to identify candidates whose skills and qualifications align with a job description. Manually comparing resumes can be time-consuming.

The **AI Screening Resume Analyzer** aims to simplify this process by extracting resume text, identifying relevant skills, and analyzing the alignment between a resume and a job description.

The project combines PDF text extraction and AI capabilities to provide structured insights that can support resume screening.

## ✨ Key Features

- **📄 Resume Upload:** Upload a resume in PDF format for analysis.
- **📝 Job Description Matching:** Compare resume content against a provided job description.
- **🛠️ Skill Extraction:** Identify relevant skills mentioned in the resume.
- **🧠 AI-Powered Analysis:** Use Hugging Face models to support natural language analysis.
- **🖥️ Interactive Interface:** Use a Streamlit interface to interact with the application.

*Note: AI-powered analysis and the interface details should reflect the functionality implemented in your current code.*

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core application logic |
| Streamlit | Web interface and application framework |
| Hugging Face | AI models and natural language processing |
| PyPDF2 | Extracting text from PDF resumes |
| Git and GitHub | Version control and project hosting |

## ⚙️ How It Works

1. **Upload a resume:** The user uploads a candidate's resume as a PDF file.
2. **Extract resume text:** PyPDF2 extracts readable text from the PDF.
3. **Enter a job description:** The user provides the requirements for the target role.
4. **Extract skills:** The application identifies relevant skills from the resume.
5. **Analyze the match:** The application compares resume information with the job description.
6. **Display results:** Streamlit presents the analysis to the user.

The exact analysis method depends on the Hugging Face model and matching logic configured in the application.

## 📂 Project Structure

The following is a suggested structure. Adjust it to match your actual files.

```text
AI-Screening-Resume-Analyzer/
│
├── app.py                 # Main Streamlit application
├── requirements.txt       # Python dependencies
├── README.md              # Project documentation
├── .gitignore             # Files excluded from Git
├── .env.example           # Example environment variables, if needed
└── sample_resumes/        # Optional sample PDFs
```

## 🚀 Getting Started

Follow these steps to run the project locally.

### Prerequisites

- Python 3.10 or a compatible version for your dependencies
- pip
- Git (optional, for cloning the repository)
- Internet access if your application downloads Hugging Face models at runtime

### 1. Clone the repository

Replace the placeholder with your actual GitHub repository URL.

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd AI-Screening-Resume-Analyzer
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate the environment.

**Windows:**

```bash
venv\Scripts\activate
```

**macOS / Linux:**

```bash
source venv/bin/activate
```

### 3. Install dependencies

If your project already contains a `requirements.txt` file:

```bash
pip install -r requirements.txt
```

Otherwise, install the primary packages:

```bash
pip install streamlit PyPDF2 transformers
```

Install any additional libraries required by your selected Hugging Face model. Some models require PyTorch or other model-specific dependencies.

### 4. Run the application

If your main application file is named `app.py`, run:

```bash
streamlit run app.py
```

If your file has a different name, replace `app.py` with the correct filename.

Streamlit will display a local URL in your terminal. Open that URL in your browser to use the application.

## 💡 Example Use Case

**Scenario:** A recruiter wants to evaluate a candidate for a Python Developer role.

**Input:**
- A candidate's resume in PDF format
- A job description listing Python, SQL, REST APIs, and data analysis requirements

**Potential analysis results:**
- Skills extracted from the resume
- Relevant keywords found in the job description
- Skills or requirements that may need further review
- A summary of how the resume aligns with the role

These results are illustrative. Actual outputs depend on the implemented matching logic and selected AI model.

## 🔐 Privacy and Responsible Use

- Resumes may contain personal and sensitive information. Handle uploaded documents securely.
- Do not commit private resumes, access tokens, or API keys to GitHub.
- If Hugging Face authentication is required, store credentials securely rather than hardcoding them.
- Do not retain uploaded files longer than necessary.
- AI-generated results may contain errors or overlook relevant qualifications.
- Use the application as a decision-support tool, not as the sole basis for hiring decisions. Human review is essential.

## 🔮 Future Enhancements

Potential improvements include:

- Support for DOCX resumes
- More detailed experience and education extraction
- Explainable resume-to-job matching scores
- Downloadable analysis reports
- Batch resume processing
- Resume comparison dashboard
- Testing for accuracy, fairness, and bias
- Deployment to a cloud platform

## 🤝 Contributing

Contributions and suggestions are welcome.

1. Fork the repository.
2. Create a feature branch.
3. Commit your changes.
4. Open a pull request describing your improvements.

## 📄 License

A license has not yet been specified. If you plan to publish the project for others to use, choose an appropriate open-source license and include a `LICENSE` file.

## 👨‍💻 Author

**Your Name**

- GitHub:
- LinkedIn: www.linkedin.com/in/arajit-das-9b398b2ba


Replace these placeholders with your own profile links.

---

⭐ If you find this project useful, consider giving the repository a star!

