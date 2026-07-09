# CLAUDE.md - Project Context for AI Assistants

## Stack
- **Runtime**: Node.js
- **Framework**: Express.js v5.2.1
- **Package Manager**: npm

## Conventions

### Code Style
- Use ES6+ syntax (const, let, arrow functions, template literals)
- 2-space indentation
- Single quotes for strings
- Semicolons required
- camelCase for variables and functions
- PascalCase for classes

### API Design
- RESTful endpoints
- JSON request/response format
- HTTP status codes: 200 (success), 201 (created), 400 (bad request), 500 (server error)
- Error responses: `{ "error": "description" }`
- Success responses: `{ "message": "description", "data": {...} }`

### Git Workflow
- Use Conventional Commits format:
  - `feat:` - New features
  - `fix:` - Bug fixes
  - `docs:` - Documentation changes
  - `style:` - Code style changes (formatting, etc.)
  - `refactor:` - Code refactoring
  - `test:` - Adding tests
  - `chore:` - Maintenance tasks

### Project Structure
```
assignment-1/
├── app.js          # Main server entry point
├── package.json    # Dependencies and scripts
├── .gitignore      # Git ignore rules
├── LICENSE         # MIT License
├── README.md       # Project documentation
└── CLAUDE.md       # This file
```

### Environment
- Default port: 3000 (configurable via PORT environment variable)
- Development: `npm run dev`
- Production: `npm start`

### Dependencies
- Express.js for HTTP server
- No additional middleware currently configured