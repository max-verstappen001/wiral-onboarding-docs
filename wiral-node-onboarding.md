# Wiral Node - AI Backend Service

A Node.js backend service that integrates with Chatwoot (Vibes-Wiral) to provide AI-powered customer support through RAG (Retrieval-Augmented Generation), automated follow-ups, and intelligent conversation handling.

## 🚀 Features

- **RAG (Retrieval-Augmented Generation)**: Upload and query documents using OpenAI embeddings
- **Multi-file Support**: Handle PDFs, text files, and URLs as knowledge sources
- **Azure Integration**: Support for Azure OpenAI services
- **Automated Follow-ups**: Schedule and send follow-up messages based on conversation status
- **AI Attribute Extraction**: Automatically extract and classify customer attributes
- **Lead Classification**: Intelligent lead scoring and ranking
- **Booking Integration**: Google Calendar integration for appointment scheduling
- **Webhook Handling**: Process Chatwoot webhooks for real-time conversation updates
- **SQLite Logging**: Comprehensive logging system with queryable database

---

## 📋 Prerequisites

- **Node.js** v18+ and npm/pnpm
- **MongoDB** (running locally or accessible)
- **PostgreSQL** (use the Dockerized instance from Vibes-Wiral)
- **Redis** (use the Dockerized instance from Vibes-Wiral)
- **OpenAI API Key**
- **Running Vibes-Wiral instance** (see [Vibes-Wiral onboarding](../Vibes-Wiral/Vibes-Wiral-onboarding.md))

---

## 🛠️ Local Setup

### 1) Clone and Install

```bash
git clone https://github.com/Subashmaniwiral6/wiral-node.git
```

### 2) Environment Configuration
In your IDE search option search for https://app.wiral.ai/should show in 4-6 files change them to your local host connection.

Create a `.env` file in the project root:

```env

OPENAI_API_KEY=
CHATWOOT_URL="http://localhost:3000"
MONGODB_URI="mongodb://localhost:27017/wiral"
GOOGLE_SERVICE_ACCOUNT_KEY_FILE=./config/google-service-account.json

LANGFUSE_BASE_URL="https://us.cloud.langfuse.com"
LANGFUSE_SECRET_KEY=
LANGFUSE_PUBLIC_KEY=
LANGFUSE_ENABLED=true


DB_NAME=chatwoot_development
DB_USER=postgres
DB_PASSWORD=postgres
DB_HOST=localhost
DB_PORT=5433


# ENCRYPTION_KEY=
# CONTAINER_NAME=
# STORAGE_NAME=

# FIRECRAWL_API_KEY=

REDIS_URL=redis://redis:6379

```
```bash
npm install
# or
pnpm install
```
### 3) Link to Vibes-Wiral Docker Services

**Prerequisites**: Vibes-Wiral must be running in Docker. Follow [Vibes-Wiral onboarding guide](../Vibes-Wiral/Vibes-Wiral-onboarding.md) first.

**Verify Vibes-Wiral services are running:**

```bash
cd ~/wiral/Vibes-Wiral
docker compose ps
```

You should see `postgres`, `redis`, and `rails` services running.

**Test connections from your local machine:**

```bash
# Test PostgreSQL
psql -h localhost -p 5433 -U postgres -d chatwoot_development
# Password: postgres

# Test Redis
redis-cli -h localhost -p 6379 ping
# Should return: PONG
```

### 4) Setup MongoDB (Local)

If you don't have MongoDB installed locally:

**Ubuntu/WSL:**
```bash
# Install MongoDB
sudo apt update
sudo apt install -y mongodb

# Start MongoDB
sudo systemctl start mongodb
sudo systemctl enable mongodb

# Verify
mongosh
```

**macOS (Homebrew):**
```bash
brew tap mongodb/brew
brew install mongodb-community
brew services start mongodb-community
```

**Windows:**
Download and install from [MongoDB Download Center](https://www.mongodb.com/try/download/community).

### 5) Initialize Database

```bash
# Create admin user (if needed)
node scripts/createAdminUser.js

# The PostgreSQL tables will be auto-created by the app
# MongoDB collections are created on first use
```

### 6) Start the Server

```bash
npm start
# or for development with auto-reload
npm run dev
```

Expected output:
```
🚀 Server running on http://localhost:3000
✅ MongoDB connected
✅ PostgreSQL connected
✅ Redis connected
📡 Webhook endpoint: http://localhost:3000/api/webhook/chatwoot
```

---

## 🔗 Integration with Vibes-Wiral

### Configure Webhooks in Chatwoot

1. **Access Chatwoot** (Vibes-Wiral): http://localhost:3000
2. **Login** as admin
3. **Go to**: Settings → Integrations → Webhooks
4. **Add webhook**:
   - **URL**: `http://host.docker.internal:3000/api/webhook/chatwoot`
   - **Events**: Select relevant events (message_created, conversation_updated, etc.)
   - **Secret**: Use the value from your `.env` CHATWOOT_WEBHOOK_SECRET

> **Note**: Use `host.docker.internal` instead of `localhost` so the Dockerized Chatwoot can reach your local Node.js server.

### Test the Connection

```bash
# From wiral-node, trigger a test webhook
curl -X POST http://localhost:3000/api/webhook/test \
  -H "Content-Type: application/json" \
  -d '{"event": "ping"}'
```

Check logs:
```bash
# In wiral-node terminal
tail -f logs/bot.log

# Or query SQLite logs
node scripts/log-manager.js --recent 20
```

---

## 📁 Project Structure

```
wiral-node/
├── config/              # Database connections (Postgres, Mongo, Redis)
├── controllers/         # API request handlers
├── docs/               # Documentation files
│   ├── MULTIPLE_FOLLOWUP_README.md
│   ├── SQLITE_LOGGING_README.md
│   └── log-api.md
├── logs/               # SQLite logging database
├── middleware/         # Auth & webhook validation
├── model/              # Mongoose & Sequelize models
├── routes/             # Express routes
├── scripts/            # Utility scripts
│   ├── createAdminUser.js
│   ├── log-manager.js
│   └── clear-followup-data.js
├── service/            # Business logic (RAG, Azure)
├── services/           # External integrations (Chatwoot, Calendar, AI)
├── uploads/            # Temporary file uploads
└── utils/              # Helpers (encryption, vector DB, logging)
```

---

## 🔑 API Authentication

### Create Admin User
```bash
node scripts/createAdminUser.js
```

### Get Access Token
```bash
curl -X POST http://localhost:3000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@wiral.com","password":"your_password"}'
```

### Use Token in Requests
```bash
curl -H "Authorization: Bearer YOUR_TOKEN" \
  http://localhost:3000/api/rag/documents
```

---

## 📚 API Endpoints

### Health Check
```bash
curl http://localhost:3000/health
```

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - User login
- `POST /api/auth/refresh` - Refresh token

### RAG Operations
- `POST /api/rag/upload` - Upload documents
- `POST /api/rag/query` - Query knowledge base
- `GET /api/rag/documents` - List documents
- `DELETE /api/rag/documents/:id` - Delete document

### Follow-ups
- `POST /api/followup/configure` - Configure sequences
- `GET /api/followup/status/:conversationId` - Get status
- `DELETE /api/followup/:conversationId` - Cancel follow-ups

### Webhooks
- `POST /api/webhook/chatwoot` - Chatwoot webhook handler

### Logs & Analytics
- `GET /api/logs/recent` - Recent logs
- `GET /api/logs/search` - Search logs
- `GET /api/analytics/dashboard` - Analytics data

**📦 Full API Documentation**: Import `postman_collection_wiral.json` into Postman.

---

## 🔧 Utility Scripts

### Log Management

```bash
# View recent logs
node scripts/log-manager.js --recent 100

# Show statistics
node scripts/log-manager.js --stats

# Search logs
node scripts/log-manager.js --search "error" 50

# Filter by level
node scripts/log-manager.js --level error

# Export logs
node scripts/log-manager.js --export logs_backup.json

# Clean old logs (30 days)
node scripts/log-manager.js --clear 30
```

### Clear Follow-up Data
```bash
node scripts/clear-followup-data.js
```

---

## 🐛 Troubleshooting

### MongoDB Connection Issues
```bash
# Check if MongoDB is running
sudo systemctl status mongodb

# Check connection string
echo $MONGODB_URI
```

### PostgreSQL Connection Issues
```bash
# Verify Vibes-Wiral Docker postgres is running
cd ~/wiral/Vibes-Wiral
docker compose ps postgres

# Test connection
psql -h localhost -p 5433 -U postgres -d chatwoot_development
```

### Redis Connection Issues
```bash
# Verify Vibes-Wiral Docker redis is running
cd ~/wiral/Vibes-Wiral
docker compose ps redis

# Test connection
redis-cli -h localhost -p 6379 ping
```

### Webhook Not Received
1. Verify wiral-node is running on port 3000
2. Check Chatwoot webhook configuration uses `host.docker.internal:3000`
3. Check webhook secret matches `.env`
4. View logs: `node scripts/log-manager.js --search "webhook"`

### OpenAI Rate Limits
- Check your API key quota
- Implement exponential backoff (already included in `aiService.js`)
- Consider using Azure OpenAI for higher limits

### File Upload Issues
```bash
# Check uploads directory permissions
ls -la uploads/
chmod 755 uploads/
```

## 🧪 Development

### Run with Auto-reload
```bash
npm run dev
```

### Run Tests (if configured)
```bash
npm test
```

### Debug Mode
```bash
DEBUG=* npm start
```

---

## 📊 Monitoring

### Real-time Logs
```bash
# Application logs
tail -f logs/bot.log

# Error logs
tail -f logs/exceptions.log

# SQLite query
node scripts/log-manager.js --stats
```

### Health Endpoint
```bash
curl http://localhost:3000/health
```

Response:
```json
{
  "status": "ok",
  "mongodb": "connected",
  "postgres": "connected",
  "redis": "connected",
  "uptime": 3600
}
```

## 📝 Quick Start Checklist

- [ ] Vibes-Wiral Docker services running (postgres, redis, rails)
- [ ] MongoDB installed and running locally
- [ ] `.env` file configured with correct ports (5433 for postgres, 6379 for redis)
- [ ] OpenAI API key added to `.env`
- [ ] Dependencies installed (`npm install`)
- [ ] Database connections verified
- [ ] Server started (`npm start`)
- [ ] Webhook configured in Chatwoot with `host.docker.internal:3000`
- [ ] Test webhook received successfully

---

## 💡 Tips

1. **Use WSL2** (Windows): Run both Vibes-Wiral Docker and wiral-node in WSL2 Ubuntu for better performance
2. **Port conflicts**: If port 3000 is taken, change `PORT` in `.env`
3. **Database persistence**: Docker volumes keep data between restarts
4. **Hot reload**: Use `npm run dev` for automatic server restarts
5. **Logs first**: Always check logs when debugging: `node scripts/log-manager.js --recent 50` or simple ../logs/

---

## 🆘 Support

- Review existing [documentation](docs/)
- Check [Postman collection](postman_collection_wiral.json) for API examples
- View logs: `node scripts/log-manager.js --search "error"`
- Verify connections: Run health check endpoint

---

**🎯 This service runs on your local machine and connects to Dockerized Vibes-Wiral databases.**

For Vibes-Wiral setup, see: [Vibes-Wiral-onboarding.md](../docs/Vibes-Wiral-Onboarding.md)