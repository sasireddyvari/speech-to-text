# Speech to Text

Speech recognition application using audio inputs and the SpeechRecognition Python library.

## Implemented capabilities

- Developed audio transcription using the SpeechRecognition library.
- Separated speech recognition from application and client interfaces.

## Architecture / workflow

```text
Audio input → speech recognition backend → transcription → application response
```

## Advantages and trade-offs

Transcription quality depends on the recognition backend and audio quality. Handle audio with appropriate consent and privacy controls.

## Repository structure

`speechToText.py`, `app.py`, `clientApp.py`, `audio.wav`, `requirements.txt`, `howtorun.txt`, `templates/`.

## Installation and usage

Review the requirements and `howtorun.txt`; configure any backend credentials and use compatible audio formats.
