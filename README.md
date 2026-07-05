# Financial Performance Reporting Agent

An AI-powered Financial Performance Reporting Agent built with **LangGraph**, **LangChain**, **Streamlit**, **GitHub Models**, and **Tavily Search**. The application analyzes a company's financial data from a CSV file, researches competitors, compares financial performance, incorporates feedback through multiple revision cycles, and generates a comprehensive financial report.

---

## Features

* Upload company financial data as a CSV file.
* Analyze financial performance using AI.
* Research competitors using Tavily Search.
* Compare company performance against competitors.
* Multi-step workflow built with LangGraph.
* Iterative feedback and revision process.
* Generate a professional financial performance report.
* Interactive web interface using Streamlit.

---

## Tech Stack

* Python 3.11+
* Streamlit
* LangChain
* LangGraph
* GitHub Models (GPT-4.1 Mini)
* Tavily Search API
* Pandas
* SQLite Checkpointer
* Python Dotenv

---

## Project Structure

```text
financial-performance-reporting-agent/
│
├── app.py
├── requirements.txt
├── README.md
├── .gitignore
├── .env                 # Create this yourself (not included)
├── data/
│   └── financials.csv
└── .streamlit/
    └── config.toml
```

---

## Prerequisites

* Python 3.11 or newer
* Git
* GitHub Account
* Tavily Account

---

## Installation

### 1. Clone the repository

```bash

cd financial-performance-reporting-agent
```

---

### 2. Create a Virtual Environment (Recommended)

#### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

#### Linux / macOS

```bash
python3 -m venv venv
source venv/bin/activate
```

---

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Create the Environment File

This project **does not include API keys**.

Create a file named **`.env`** in the project root directory.

Add the following:

```env
GITHUB_TOKEN=your_github_models_token
TAVILY_API_KEY=your_tavily_api_key
```

---

## Getting API Keys

### GitHub Models API Token

1. Sign in to your GitHub account.
2. Enable access to GitHub Models.
3. Generate a Personal Access Token (PAT) with access to GitHub Models.
4. Copy the token into the `.env` file.

Example:

```env
GITHUB_TOKEN=github_pat_xxxxxxxxxxxxxxxxx
```

---

### Tavily API Key

1. Create an account on Tavily.
2. Generate an API Key from your dashboard.
3. Copy it into the `.env` file.

Example:

```env
TAVILY_API_KEY=tvly-xxxxxxxxxxxxxxxxxxxx
```

---

## Running the Application

Start the Streamlit server:

```bash
streamlit run app.py
```

The application will open automatically in your browser.

If not, open the URL shown in the terminal (usually):


```

---

## Using the Application

1. Enter the financial analysis task.
2. Enter competitor names (one per line).
3. Select the maximum number of revision cycles.
4. Upload your financial CSV file.
5. Click **Start Analysis**.
6. Review the generated financial report.

---

## Example CSV

```csv
Year,Revenue,Expenses,Profit
2022,1200000,900000,300000
2023,1500000,1100000,400000
2024,1800000,1250000,550000
```

---

## Dependencies

Main libraries used:

* Streamlit
* LangChain
* LangGraph
* LangChain OpenAI
* Tavily Python SDK
* Pandas
* Pydantic
* Python Dotenv

Install all dependencies using:

```bash
pip install -r requirements.txt
```

---

## Security

This repository **does not include**:

* `.env`
* API Keys
* Tokens
* Secrets

Please create your own `.env` file before running the application.

Ensure `.env` is listed in `.gitignore`:

```text
.env
```

---

## Future Improvements

* PDF report export
* Financial charts and visualizations
* Multi-company comparison
* Database integration
* Historical trend analysis
* Dashboard analytics
* Cloud deployment
* Authentication and user management

---

## License

This project is licensed under the MIT License.

---

## Author 
GitHub: https://github.com/Vishnu-gitch/

LinkedIn: https://www.linkedin.com/in/vishnu-ramesh-k-65066430a/

Developed as an AI-powered Financial Performance Reporting Agent using LangGraph, Streamlit, GitHub Models, and Tavily Search.
# financial-performance-reporting-agent
