# API Reference - Chatbot Console Application

## Overview
This document provides a technical overview of the chatbot console application in this repository.

The chatbot supports:
- interactive mode
- command-line mode
- a CSV-based knowledge base in `intents.csv`
- optional file logging
- add, remove, and list operations for chatbot knowledge entries

## Main File
`chatbot_app.py` is the main entry point.

It provides:
- CLI argument parsing
- loading intents from CSV
- matching user questions to patterns
- optional logging to `logs/birdsbot.log`
- add, remove, and list operations through CLI flags

## CLI Options
- `-q`, `--question`: ask a question and exit
- `-l`, `--list-questions`: list internal knowledge base entries
- `--self-test`: run the built-in smoke test
- `--filepath`: use a custom CSV file
- `--log`: enable file logging
- `--log-level`: choose the log level when logging is enabled
- `--add`: add a question or answer
- `--remove`: remove a question or answer
- `--answer`: answer text used with `--add` or `--remove`
- sensor and weather options: `--sensor-file`, `--sensor-report`, `--avg-temp`, `--compare-weather`, `--monitor`, `--location`, `--lecture-start`, `--lecture-end`, `--idle-led`, `--idle-led-interval`

## Examples
```bash
python3 chatbot_app.py -q "hello"
python3 chatbot_app.py -q "hello" -q "what are your hours?"
python3 chatbot_app.py --self-test
python3 chatbot_app.py --log --log-level INFO -q "hello"
```

## Key Functions
- `setup_file_logging(...)`: configures runtime logging
- `load_intents_from_csv(...)`: loads chatbot data from CSV
- `save_intents_to_csv(...)`: writes chatbot data back to CSV
- `get_response(...)`: returns a response for user input
- `main()`: parses CLI arguments and routes execution
