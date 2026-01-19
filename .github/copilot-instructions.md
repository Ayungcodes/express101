# Express.js 101 - AI Coding Guidelines

## Architecture Overview
This is a simple Express.js REST API server with in-memory data storage. Key components:
- `server.js`: Main application entry point with middleware setup and route mounting
- `routes/posts.js`: CRUD operations for posts at `/api/posts`
- `middleware/logger.js`: Request logging middleware
- `public/`: Static HTML files (serving currently commented out in `server.js`)

## Project Structure & Conventions
- **ES Modules**: Uses `import/export` with `.js` file extensions (configured via `"type": "module"` in `package.json`)
- **Router Pattern**: Route handlers in separate files under `routes/`, exported as default Express routers
- **Middleware Pattern**: Custom middleware in `middleware/`, exported as default functions
- **In-Memory Storage**: Data stored in arrays within route files (e.g., `posts` array in `routes/posts.js`)
- **Error Handling**: Returns appropriate HTTP status codes with JSON error messages

## API Patterns
- **RESTful Routes**: Standard CRUD at `/api/posts` (GET, POST, PUT, DELETE)
- **Query Parameters**: Use `req.query` for optional filters (e.g., `?limit=3` in posts listing)
- **Request Body**: Parsed via `express.json()` and `express.urlencoded()` for POST/PUT data
- **ID Handling**: Parse route params as integers (e.g., `parseInt(req.params.id)`)

## Development Workflow
- **Start Dev Server**: `npm run dev` (uses `--watch` for auto-restart and `--env-file=.env` for environment variables)
- **Production Start**: `npm start` (runs `node server`)
- **Port Configuration**: Defaults to 8080, override with `PORT` environment variable

## Code Examples
### Adding a New Route
```javascript
// In routes/example.js
import express from "express";
const router = express.Router();

router.get("/", (req, res) => {
  res.json({ message: "Example route" });
});

export default router;
```

### Using in Server
```javascript
// In server.js
import example from "./routes/example.js";
// ...
app.use("/api/example", example);
```

### Middleware Usage
```javascript
// In server.js
import logger from "./middleware/logger.js";
// ...
app.use(logger);
```

## Key Files to Reference
- `routes/posts.js`: Exemplifies CRUD operations and in-memory data management
- `server.js`: Shows middleware setup, route mounting, and server configuration
- `package.json`: Defines ES modules and npm scripts</content>
<parameter name="filePath">c:\Users\AYUNG\Desktop\Expressjs101\.github\copilot-instructions.md