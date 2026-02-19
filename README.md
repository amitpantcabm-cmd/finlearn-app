# 🚀 FinLearn — Gamified Stock Market Learning Platform

A full-stack gamified financial education web app built with **FastAPI** + modern HTML/JS, deployable to **Netlify**.

---

## ✨ Features

| Feature | Description |
|--------|-------------|
| 🎮 **Simulated Games** | Beginner/Moderate (Free) + Advanced (Paid) with NSE mock data |
| 📖 **Market Stories** | Indian & Global market events explained simply |
| 👥 **Community** | User posts, likes, replies + direct admin contact |
| 📝 **Daily Blogs** | Market analysis & learning content by admin |
| ℹ️ **About Us** | Mission, features, disclaimer |
| 🤖 **AI Coach** | Floating AI chat widget (plug in any AI API) |
| 🔐 **Google Auth** | Secure Google OAuth 2.0 login |
| 💳 **Razorpay** | Secure payment for Premium access |
| 🌙 **Dark/Light Mode** | Smooth theme toggle |

---

## 🏗️ Project Structure

```
finlearn/
├── app/
│   ├── main.py              # FastAPI app entry point
│   ├── routers/
│   │   ├── games.py         # Game scenarios + NSE data
│   │   ├── stories.py       # Market stories API
│   │   ├── community.py     # Community posts API
│   │   ├── blogs.py         # Blog posts API
│   │   ├── auth.py          # Google OAuth API
│   │   └── payment.py       # Razorpay API
│   ├── models/
│   │   └── schemas.py       # Pydantic data models
│   └── services/
│       ├── market_data.py   # Mock NSE stock data engine
│       ├── ai_service.py    # AI integration (OpenAI/Anthropic)
│       └── payment_service.py # Razorpay service
├── netlify/
│   └── functions/
│       └── api.py           # Mangum wrapper for Netlify
├── public/
│   └── index.html           # Complete frontend SPA
├── netlify.toml             # Netlify build + redirect config
├── requirements.txt
├── run.py                   # Local dev server
└── .env.example             # Environment variables template
```

---

## 🚀 Quick Start (Local)

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Copy and fill env variables
cp .env.example .env

# 3. Run locally
python run.py
# → App runs at http://localhost:8000
```

---

## 🌐 Deploy to Netlify

### Option A: Netlify CLI
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Login
netlify login

# Deploy
netlify deploy --prod
```

### Option B: Netlify Dashboard (Recommended)
1. Push your code to **GitHub**
2. Go to [netlify.com](https://netlify.com) → **Add new site** → **Import from Git**
3. Select your repository
4. Build settings are auto-detected from `netlify.toml`
5. Add environment variables in **Site Settings → Environment Variables**

### Environment Variables to Add in Netlify:
```
GOOGLE_CLIENT_ID      = your-google-client-id
RAZORPAY_KEY_ID       = rzp_live_...
RAZORPAY_KEY_SECRET   = your-secret
AI_PROVIDER           = openai
AI_API_KEY            = sk-...
```

---

## 🔑 Setting Up Integrations

### Google OAuth
1. Go to [console.cloud.google.com](https://console.cloud.google.com)
2. Create project → Enable "Google+ API"
3. Create OAuth 2.0 credentials
4. Add your Netlify domain to authorized origins
5. Copy Client ID → `GOOGLE_CLIENT_ID`

### Razorpay
1. Sign up at [razorpay.com](https://razorpay.com)
2. Dashboard → Settings → API Keys → Generate Key
3. Copy Key ID & Secret → env variables

### AI Integration
```python
# In app/services/ai_service.py, set:
AI_PROVIDER=openai    # Uses GPT-4o-mini
# OR
AI_PROVIDER=anthropic # Uses Claude Haiku
```

---

## 🎮 Game System

- **Beginner** (Free): 15 scenarios covering basics
- **Moderate** (Free): 20 scenarios on valuation & analysis  
- **Advanced** (Premium ₹199/mo or ₹1499/yr): Live NSE simulation, options trading, AI analytics

XP points are awarded per correct answer. Badges unlock at milestones.

---

## 📊 NSE Data

The platform uses **simulated market data** that mirrors real NSE pricing patterns with a mock 15-minute delay. For actual delayed NSE data, integrate:
- [NSE India API](https://www.nseindia.com/)
- [Alpha Vantage](https://www.alphavantage.co/) (free tier available)
- [Yahoo Finance API](https://finance.yahoo.com/)

---

## ⚠️ Disclaimer

FinLearn is an **educational platform only**. All simulations use mock data for learning purposes. Not financial advice.

---

## 🛠️ Tech Stack

- **Backend**: FastAPI + Python 3.11+
- **Frontend**: Vanilla JS + Tailwind CSS + GSAP animations
- **Deployment**: Netlify (serverless via Mangum)
- **Auth**: Google OAuth 2.0
- **Payments**: Razorpay
- **AI**: OpenAI GPT / Anthropic Claude (configurable)
