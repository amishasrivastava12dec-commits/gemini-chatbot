# Project Documentation

## Introduction

The AI chatbot is a web-based application that allows users to interact with an artificial intelligence model.

## System Architecture


User
 |
 |
Frontend (HTML/CSS/JS)
 |
 |
Node.js Server
 |
 |
Gemini API
 |
 |
AI Response



## Working Process

1. User enters a message.
2. Frontend sends the request to the server.
3. Server processes the request.
4. API sends the query to the AI model.
5. AI generates a response.
6. Response is displayed to the user.


## Backend

The backend is developed using Node.js and Express.js.

Responsibilities:

- Handling API requests
- Connecting with AI model
- Sending responses


## Frontend

Frontend provides:

- Chat interface
- User input box
- Message display


## Security

API keys are stored in environment variables instead of source code.


## Future Improvements

- Voice input
- Chat history
- User authentication
- Better UI design