# Installation Guide

## Requirements
- Python 3.10 or higher
- `pip`
- Git

Optional:

- `sense-hat` for Raspberry Pi hardware features

## Get The Project
Clone the repository or download the ZIP, then open a terminal in the project folder.

```bash
git clone <your-github-repo-url>
cd chatbot_project_main
```

## Install Dependencies
Create a virtual environment if you want:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install required packages:

```bash
python3 -m pip install -r requirements.txt
```

## Run The Chatbot
Interactive mode:

```bash
python3 chatbot_app.py
```

Exit with:

```text
bye
quit
exit
```

Command-line mode:

```bash
python3 chatbot_app.py -q "hello" -q "what are your hours?"
```

Self-test mode:

```bash
python3 chatbot_app.py --self-test
```

## Run The Admin Panel
```bash
python3 admin_web.py
```

Then visit `http://127.0.0.1:5000/admin`.

## Troubleshooting
If Flask is missing:

```bash
python3 -m pip install -r requirements.txt
```

If `intents.csv` cannot be found, run commands from the project root.
