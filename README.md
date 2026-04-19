# AI-Ready Chatbot System
*Designed for extensibility towards AI-driven workflows and automation systems.*

## Overview
BirdsBot is a Python-based chatbot system designed to process structured user queries through rule-based intent recognition and provide automated responses.

The system is built with extensibility in mind and serves as a foundation for AI-integrated chatbot systems and workflow-based automation solutions.

## Problem
Handling repetitive user queries manually or using static systems can be inefficient and difficult to scale.

## Solution
This project implements a modular chatbot system that processes structured input data and can be extended with AI-based components and automation workflows.

## Features
- Rule-based intent recognition from `intents.csv`
- Interactive console chat
- Command-line question mode with repeated `-q` flags
- Built-in self-test mode
- Optional file logging
- Trivia question support
- Weather and sensor reporting utilities
- Simple Flask admin panel for browsing chatbot data
- Optional Sense HAT support for Raspberry Pi environments

## Project Structure
- `chatbot_app.py` - main chatbot application and CLI
- `admin_web.py` - Flask-based admin panel
- `intents.csv` - chatbot intents and responses
- `trivia_questions.json` - trivia dataset
- `weather_data.csv` - sample weather data
- `demo_sensor_readings.csv` - sample sensor readings
- `Docs/` - installation, usage, API reference, and project notes
- `templates/` - admin HTML templates

## Requirements
- Python 3.10+
- `Flask` for the admin panel
- `sense-hat` only if you want Raspberry Pi LED or sensor features

Install dependencies:

```bash
python3 -m pip install -r requirements.txt
```

## Run The Chatbot
Interactive mode:

```bash
python3 chatbot_app.py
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

Then open `http://127.0.0.1:5000/admin`.

## Notes
- Runtime files such as `logs/` and `sensor_readings.csv` are ignored by Git.
- Sense HAT features degrade gracefully when the hardware library is not installed.

## Future Improvements
- Integration with LLM-based systems (OpenAI / local models)
- API-based chatbot interface
- Integration with automation tools (n8n, Power Automate)