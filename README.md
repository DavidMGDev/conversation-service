# QuickSpeak: conversation service

The backend that ran the chats in QuickSpeak, a team project from 2025: an app to practice a language by chatting with AI characters. The user writes to a character, for example Aurora in Spanish or Hans in German, and Google Gemini answers in that character's personality and language.

This repository is only the conversation part. The service is no longer online.

## The whole system

| Part | What it did | Code |
|---|---|---|
| **Conversation service** | Characters, chats and personal dictionaries | this repository (Node, Express) |
| Notification service | Reads events from a queue and sends them to the user in real time | [notification-service](https://github.com/lenokeckler/notification-service) (Python, FastAPI) |
| User service | Accounts and login | [user_service_quickspeak](https://github.com/KthArg/user_service_quickspeak) (Java) |
| Web app | Browser client | [quickspeak_web](https://github.com/KthArg/quickspeak_web) (Next.js) |
| Android app | Phone client | [Quickspeak-Android](https://github.com/DavidMGDev/Quickspeak-Android) (Kotlin) |

## What happens when a user sends a message

1. The service finds the chat in Cosmos DB (through its MongoDB API), or creates it, and saves the message.
2. It sends Gemini the character's personality and interests plus the last 10 messages.
3. It saves the reply.
4. It puts a `NEW_MESSAGE` event on an Azure Service Bus queue, for the notification service to read.
5. It returns the reply.

If the queue is not configured or fails, the chat still works. The error is only logged.

## Endpoints

| Method and path | What it does |
|---|---|
| `GET /health` | Says the process is running. It does not check the database. |
| `GET /speakers/catalog` | All the characters |
| `GET /speakers/saved`, `POST /speakers/add` | Placeholders: the first returns the first three characters, the second saves nothing |
| `GET /chat/session/:sessionId` | A chat and its messages |
| `POST /chat/session/:sessionId/message` | Sends a message (`userId` and `text` in the body) and returns the reply |
| `GET /chats/recent?userId=` | The user's 10 latest chats |
| `GET /dictionary/catalog?userId=` | The user's dictionaries |
| `GET /dictionary/words?userId=&language=` | The words in one dictionary |
| `POST /dictionary/words/update-translations` | Translates pending words with Gemini |
| `POST /dictionary/words/:id/forget` | Deletes a word |

## Run it

You need Node 20, a MongoDB or Cosmos DB database, and a Gemini API key. Create a `.env` file:

```env
NODE_ENV=development
MONGO_URI=mongodb://localhost:27017/quickspeak
GEMINI_API_KEY=your-key
# Optional
SERVICE_BUS_CONNECTION_STRING=
CORS_ORIGIN=http://localhost:3000
PORT=3004
```

```bash
npm install
npm run seed    # deletes the characters in the database and loads the 8 default ones
npm run dev
curl http://localhost:3004/speakers/catalog
```

The code asks for the model `gemini-2.0-flash-exp`. If Google no longer offers it, change the name in `src/services/geminiService.js`.

## CI/CD

A GitHub Actions workflow runs on every push to `main`:

1. **Build:** installs the dependencies on Node 20 and uploads the result as an artifact.
2. **Deploy:** signs in to Azure with OpenID Connect and publishes the artifact to Azure App Service. OpenID Connect gives the job a short-lived token, so no Azure password is stored in GitHub.

There are no automated tests, so the workflow only proves that the dependencies install.

## Known limits

- **Requests are not authenticated here.** `src/middleware/auth.js` checks JWTs, but no route uses it. The user is whatever `userId` the request says.
- **The client certificate check does not run on Azure.** It turns itself off on App Service, where Azure ends the TLS connection before the request reaches the app. With the check on outside Azure, the server answers every request with an error, because it only speaks HTTP.
- The code to add a word to a dictionary exists, but no endpoint calls it.
- Translations always go to English, French and German.
