
# AI Email Personalization & Ghostwriting Agent

A multi-agent AI email automation system built using **CrewAI, Python, and Groq LLM**. This project uses two AI agents to personalize email templates based on recipient information and rewrite them in a friendly, engaging, and slightly sales-oriented tone.

## Project Overview

Writing personalized emails manually for multiple recipients can be time-consuming.

This project automates the process using a multi-agent architecture:

- **Email Personalizer Agent:** Personalizes email templates using recipient details such as name, bio, and previous conversations.
- **Ghostwriter Agent:** Rewrites the personalized email in a friendly, informal, engaging, and slightly sales-oriented writing style.

The final email drafts are saved as individual `.txt` files.

## Features

- Multi-agent collaboration using CrewAI.
- AI-powered email personalization.
- Recipient-specific email generation using CSV data.
- Ghostwriting with a consistent writing style.
- Groq LLM integration.
- Automatic email draft generation.
- Individual output files for each recipient.

## Tech Stack

- Python
- CrewAI
- Groq LLM
- LangChain
- CSV
- Python Dotenv

## Project Structure

```text
ai-email-personalization-agent/
│
├── agents.py
├── tasks.py
├── main.py
├── data/
│   └── clients_small.csv
├── output/
├── .env
├── .gitignore
├── requirements.txt
└── README.md
```

## How It Works

1. Reads recipient information from a CSV file.
2. Creates an Email Personalizer Agent.
3. Personalizes the predefined email template for each recipient.
4. Passes the personalized draft to the Ghostwriter Agent.
5. Rewrites the email in the specified writing style.
6. Saves the generated email drafts in the output directory.

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/ai-email-personalization-agent.git
cd ai-email-personalization-agent
```


## Environment Setup

Create a `.env` file in the root directory:

```env
GROQ_API_KEY=your_groq_api_key
```

Get your API key from:

https://console.groq.com/

## Run the Project

```bash
python main.py
```

## Input Data

The CSV file should contain these columns:

- first_name
- last_name
- email
- bio
- last_conversation

## Output

The system generates personalized email drafts for each recipient and saves them in the `output/` directory.

## Future Improvements

- Integrate email sending through Gmail API.
- Build a web interface using FastAPI.
- Add human approval before sending emails.
- Support multiple email templates.
- Add error handling and logging.
- Add support for additional LLM providers.

## Author

Keerthana Sankar

Computer Science and Technology Student

Interested in Agentic AI, Generative AI, and Python Development.
