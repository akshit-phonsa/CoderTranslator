# Code Translator

A web app that translates, explains, fixes, and optimizes code using AI. It has a React frontend and a Spring Boot (WebFlux) backend that calls the [Perplexity API](https://docs.perplexity.ai/).

## Features

- **Translate** code from one language to another
- **Explain** what a piece of code does
- **Fix** syntax errors and bugs
- **Optimize** for performance and readability
- **Fix & Optimize** in a single step

The translator supports JavaScript, TypeScript, Python, Java, Kotlin, Scala, C++, C#, Go, Rust, Ruby, PHP, Swift, Dart, R, and Perl.

## Tech stack

| Layer    | Technology                                     |
| -------- | ---------------------------------------------- |
| Backend  | Java 22, Spring Boot 3.5, WebFlux, Maven       |
| Frontend | React 18, React Bootstrap, Framer Motion, Axios |
| AI       | Perplexity `sonar` model                       |

## Getting started

### Prerequisites

- JDK 22 or later
- Node.js and npm
- A Perplexity API key

### 1. Configure API keys

```bash
cp .env.example .env
```

Set these values in `.env`:

| Variable             | Description                                                                  |
| -------------------- | ---------------------------------------------------------------------------- |
| `PERPLEXITY_API_KEY` | Your Perplexity API key                                                      |
| `OPENAI_API_KEY`     | Must be set for the backend to start, but is not used yet. Any value works. |

Never commit `.env`.

### 2. Start the backend

Spring Boot doesn't read `.env` by itself, so load it into your shell first:

```bash
set -a; source .env; set +a
./mvnw spring-boot:run
```

The API runs at http://localhost:8080.

### 3. Start the frontend

In a second terminal:

```bash
cd frontend
npm install
npm start
```

Open http://localhost:3000. The development server forwards `/api` requests to the backend.

## API

All endpoints accept `POST` requests with a JSON body.

| Endpoint            | Required fields                    | Optional fields                     |
| ------------------- | ---------------------------------- | ----------------------------------- |
| `/api/translate`    | `sourceLang`, `targetLang`, `code` |                                     |
| `/api/explain`      | `sourceLang`, `code`               | `targetLang` (defaults to `English`) |
| `/api/fix`          | `sourceLang`, `code`               |                                     |
| `/api/optimize`     | `sourceLang`, `code`               |                                     |
| `/api/fix-optimize` | `sourceLang`, `code`               |                                     |

Example:

```bash
curl -X POST http://localhost:8080/api/translate \
  -H "Content-Type: application/json" \
  -d '{"sourceLang": "Python", "targetLang": "Java", "code": "print(\"Hello\")"}'
```

Every endpoint returns the same shape:

```json
{
  "translatedCode": "System.out.println(\"Hello\");",
  "model": "sonar",
  "rawModelOutput": "{ ... }"
}
```

`translatedCode` holds the result for every endpoint, including explanations. If Perplexity returns an error, `translatedCode` is empty and `rawModelOutput` contains the error.

## Project structure

```
├── src/main/java/.../code_translator/
│   ├── controller/   # REST endpoints
│   ├── service/      # Perplexity and OpenAI clients
│   ├── dto/          # Request and response models
│   ├── config/       # CORS and WebClient setup
│   └── util/         # Prompt builder
├── src/main/resources/application.properties
├── frontend/src/
│   ├── components/   # One component per tab
│   └── services/     # API client
└── pom.xml
```

## Tests

With the environment variables loaded as above:

```bash
./mvnw test
```

## Known limitations

- Responses are capped at 512 tokens, so long results may be cut off.
- The Docker setup is incomplete: the `Dockerfile` uses JDK 21 while the project targets Java 22, and `docker-compose.yml` expects a `frontend/Dockerfile` that doesn't exist.
- `npm start` in the project root doesn't work, because its backend script points to the wrong folder. Start the backend and frontend separately.
