# Voice Assistant with OpenAI GPT and IBM Watson

A web-based voice assistant. Speak or type a question, and the assistant answers in text and reads the answer aloud.

Built as a guided project from [IBM Skills Network](https://skills.network/): *Create a Voice Assistant with OpenAI's GPT Model and IBM Watson*.

## How it works

```
Microphone -> Flask /speech-to-text -> Watson Speech-to-Text -> text
Text -> Flask /process-message -> OpenAI GPT -> reply text
Reply text -> Watson Text-to-Speech -> audio played in the browser
```

1. The browser records audio and sends it to the Flask backend.
2. IBM Watson Speech-to-Text transcribes it.
3. The text is sent to an OpenAI GPT model, which writes a reply.
4. IBM Watson Text-to-Speech turns the reply into audio.
5. The frontend shows the reply and plays the audio.

## Features

- Voice input through the microphone, or typed input
- Spoken responses with a selectable Watson voice
- Light and dark mode toggle
- Containerized with Docker

## Tech stack

- **Backend:** Python, Flask, Flask-CORS, Requests
- **AI services:** OpenAI GPT (chat completions), IBM Watson Speech-to-Text and Text-to-Speech
- **Frontend:** HTML, CSS, JavaScript, Bootstrap, jQuery, Font Awesome
- **Deployment:** Docker

## Project structure

```
.
├── Dockerfile
├── requirements.txt
├── server.py        # Flask app and API routes
├── worker.py        # Speech-to-text, OpenAI, and text-to-speech functions
├── templates/       # index.html
└── static/          # CSS and JavaScript
```

## API endpoints

| Route | Method | Description |
|-------|--------|-------------|
| `/` | GET | Serves the web interface |
| `/speech-to-text` | POST | Takes raw audio, returns `{"text": "..."}` |
| `/process-message` | POST | Takes `{"userMessage", "voice"}`, returns the GPT reply text and base64-encoded audio |

## Running the app

This project was built in the Skills Network lab environment, where the Watson services and the OpenAI access are provided for you.

```bash
docker build . -t voice-chatapp-powered-by-openai
docker run -p 8000:8000 voice-chatapp-powered-by-openai
```

Then open the app on port 8000 in a new browser tab and allow microphone access.

Rebuild the image after every code change.

### Running outside the lab

The Watson endpoints in `worker.py` point to Skills Network lab servers, and the lab supplies the OpenAI client. To run this elsewhere, you would need to:

- Provide your own OpenAI API key and client setup
- Replace the Watson Speech-to-Text and Text-to-Speech `base_url` values with your own IBM Watson service URLs and credentials
- Keep any keys out of version control (use environment variables)

## Screenshot

![Working App](images/working_app.png)

## Acknowledgements

Project outline and frontend provided by IBM Skills Network. Licensed under Apache 2.0 (see `LICENSE`).