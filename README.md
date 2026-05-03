# 🗳️ ElectIQ — Election Process Education Assistant

> An AI-powered civic education platform that helps users understand elections, voting processes, timelines, and democratic participation — powered by **Google Gemini AI** and deployed on **Google Cloud Run**.

---

## 📋 Challenge Vertical

**Election Process Education** — Building a smart, dynamic assistant that helps users understand the election process, timelines, and steps in an interactive and easy-to-follow way.

---

## 🚀 Live Demo

🌐 **Deployed URL:** `[Your Cloud Run URL here]`

---

## 🛠️ Tech Stack & Google Services

| Service | Usage |
|---|---|
| **Google Gemini 2.0 Flash** | Core AI engine — processes all user queries with deep civic knowledge |
| **Google Cloud Run** | Serverless deployment — auto-scales, zero infrastructure management |
| **Google Cloud Build** | CI/CD pipeline for container builds |
| **Google AI Studio** | API key management and model configuration |

---

## 💡 Approach & Logic

### Problem
Many citizens lack clear, accessible information about how elections actually work. Existing resources are either too complex, biased, or fragmented across multiple sources.

### Solution
ElectIQ is a **conversational AI assistant** that:

1. **Uses Gemini 2.0 Flash** to answer natural language questions about elections with accuracy and context
2. **Maintains conversation history** — multi-turn dialogue so users can drill down into topics
3. **Provides structured topic navigation** — sidebar with pre-built topic buttons covering all key election concepts
4. **Delivers quick answers** — chip buttons for the most common questions
5. **Includes graceful fallback** — built-in responses work even without API key for demos

### AI Logic
The system uses a carefully crafted **system instruction** that enforces:
- Strict **non-partisanship** (never favors any party or candidate)
- **Structured responses** using numbered steps and bullet points
- **Civic encouragement** — always promotes democratic participation
- **Accessible language** for all literacy levels

### Conversation Flow
```
User Question → Flask API → Gemini 2.0 Flash (with history) → Formatted Response → UI
```

---

## 📁 Project Structure

```
electiq/
├── app.py                  # Flask backend with Gemini API integration
├── requirements.txt        # Python dependencies
├── Dockerfile              # Container config for Cloud Run
├── .env.example            # Environment variable template
├── .gitignore              # Excludes secrets from git
├── README.md               # This file
└── templates/
    └── index.html          # Full frontend (HTML/CSS/JS)
```

---

## ⚙️ How to Run Locally

### Prerequisites
- Python 3.11+
- A Gemini API key from [Google AI Studio](https://aistudio.google.com/apikey)

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/electiq.git
cd electiq

# 2. Create virtual environment
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set your API key
cp .env.example .env
# Edit .env and add your GEMINI_API_KEY

# 5. Run the app
export GEMINI_API_KEY=your_key_here
python app.py

# 6. Open browser
# Visit: http://localhost:8080
```

---

## ☁️ Deploy to Google Cloud Run

### Prerequisites
- Google Cloud account
- `gcloud` CLI installed and authenticated
- Docker installed (for local build) OR use Cloud Build

### Deploy with one command

```bash
# Set your project
gcloud config set project YOUR_PROJECT_ID

# Deploy directly from source (Cloud Build handles it)
gcloud run deploy electiq \
  --source . \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars GEMINI_API_KEY=your_gemini_api_key_here
```

That's it! Cloud Run will:
1. Build the Docker container via Cloud Build
2. Deploy to a managed serverless environment
3. Give you a public HTTPS URL

### Alternative: Build and push manually
```bash
# Build
docker build -t gcr.io/YOUR_PROJECT_ID/electiq .

# Push
docker push gcr.io/YOUR_PROJECT_ID/electiq

# Deploy
gcloud run deploy electiq \
  --image gcr.io/YOUR_PROJECT_ID/electiq \
  --region us-central1 \
  --allow-unauthenticated \
  --set-env-vars GEMINI_API_KEY=your_key
```

---

## 🎯 Features

- 🤖 **Gemini-Powered AI** — Real-time responses to any election question
- 💬 **Multi-turn Conversation** — Context-aware dialogue across questions  
- 📚 **12 Topic Shortcuts** — Pre-built questions for all major election concepts
- ⚡ **Quick Chips** — One-tap common questions
- 🎨 **Responsive Design** — Works on mobile, tablet, and desktop
- 🔒 **Non-Partisan** — Strictly balanced, never political
- 🌐 **Accessible** — Clear language for all literacy levels
- 🛡️ **Secure** — API keys stored as environment variables, never in code

---

## 📖 Topics Covered

- ✅ Voter registration requirements and deadlines
- ✅ Electoral College explained simply
- ✅ Election Day step-by-step guide
- ✅ Vote counting and certification process
- ✅ Primary elections and caucuses
- ✅ Mail-in and absentee voting
- ✅ Election timelines (campaign → inauguration)
- ✅ Types of elections (federal, state, local)
- ✅ Gerrymandering explained
- ✅ Campaign finance basics
- ✅ Common voting myths debunked
- ✅ Who administers elections

---

## 🔒 Security

- API keys are **never hardcoded** — always use environment variables
- `.env` file is in `.gitignore` — secrets stay local
- Cloud Run injects secrets via environment variables at runtime
- No user data is stored or logged

---

## 📝 Assumptions

1. The target audience is primarily US citizens, but responses are framed generally when applicable
2. The app requires a Gemini API key for full AI functionality; fallback responses cover common questions without it
3. Conversation history is kept in browser memory (not persisted between sessions) for privacy
4. The app is deployed as a public-facing educational tool — no authentication required

---

## 👨‍💻 Built With

- **Google Gemini 2.0 Flash** — AI responses
- **Flask** — Python web framework  
- **Google Cloud Run** — Serverless deployment
- **HTML/CSS/JS** — Frontend (no framework dependencies)

---

*Built for the Google Antigravity Election Process Education Challenge*
