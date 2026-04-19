# Usage Instructions

## How It Works
1. The chatbot loads `intents.csv`.
2. User input is normalized and compared against available patterns.
3. If a match is found, the app returns one of the configured responses.
4. If no match is found, the chatbot returns a fallback response.

## Interactive Mode
Start the chatbot:

```bash
python3 chatbot_app.py
```

Example session:

```text
13:05:42 BirdsBot: Hello! How can I help you?
13:05:46 You: hello
13:05:46 BirdsBot: Hi there!
13:05:50 You: what are your hours?
13:05:51 BirdsBot: We're open every day 9am-9pm
13:05:55 You: bye
13:05:56 BirdsBot: Goodbye!
```

## Command-Line Mode
Ask one or more questions without entering interactive mode:

```bash
python3 chatbot_app.py -q "hello" -q "what are your hours?"
```

## Self-Test
Run the built-in smoke test:

```bash
python3 chatbot_app.py --self-test
```

## Logging
Enable file logging:

```bash
python3 chatbot_app.py --log --log-level INFO -q "hello"
```

Logs are written to `logs/birdsbot.log`.

## Admin Panel
Start the Flask admin UI:

```bash
python3 admin_web.py
```

Open `http://127.0.0.1:5000/admin`.

## Data Files
- `intents.csv` stores chatbot intents, patterns, responses, and suggestions
- `trivia_questions.json` stores trivia content
- `weather_data.csv` provides example weather records
- `demo_sensor_readings.csv` provides example sensor data

## Notes
- Timestamps vary by run.
- Sense HAT features are optional and only activate when the library and hardware are available.
