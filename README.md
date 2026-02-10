# YouTube Intent-Based Music Streaming – Android

This Android project demonstrates intent-based integration with YouTube and YouTube Music for streaming audio content.

The user enters a song name, which triggers an implicit intent to open the YouTube or YouTube Music application. The selected video ID is retrieved and used to manage and play the corresponding song using YouTube REST APIs.

## Features
- Song search using user input
- Android implicit intents for YouTube and YouTube Music
- Video ID extraction from intent responses
- Audio playback handling via YouTube REST API
- Automatic app selection based on availability

## Tech Stack
- Android (Kotlin)
- Android Intents
- YouTube REST API
- Google Mobile Services (GMS)

## Security Notes
- API keys and sensitive credentials have been removed
- This repository contains a sanitized demo version for portfolio use

## Usage
1. Enter a song name
2. Select YouTube or YouTube Music
3. App redirects and plays the song
