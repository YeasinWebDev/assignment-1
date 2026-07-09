# Node.js Express.js Project

A simple Express.js server with basic REST API endpoints.

## Installation

```bash
npm install
```

## Usage

Start the server:
```bash
npm start
```

Or for development:
```bash
npm run dev
```

The server will run on `http://localhost:3000`

## API Endpoints

### GET /
Welcome message with timestamp

### GET /api/health
Health check endpoint with server uptime

### GET /api/users
Get all users (returns sample data)

### POST /api/users
Create a new user
- Body: `{ "name": "string", "email": "string" }`
- Returns: Created user object with ID

## Project Structure

```
assignment-1/
├── app.js          # Main server file
├── package.json    # Project configuration
├── node_modules/   # Dependencies
└── README.md       # This file