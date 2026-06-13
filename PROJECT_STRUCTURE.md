# Chronic Care Agent - SaaS Product (Deployable)

## 📁 Project Structure

```
chronic-care-saas-agent/          🆕 SEPARATE PROJECT
│
├── public/
│   ├── index.html                Agent UI entry point
│   └── embed.js                  Embed script (what clients add)
│
├── src/
│   ├── AgentApp.jsx             Main agent component
│   ├── PatientAnalyzer.jsx      Analysis logic
│   ├── ResultsDisplay.jsx       Results UI
│   └── styles.css               Agent styling
│
├── server/
│   ├── api.js                   Express API server
│   ├── database.js              Database connector (client's DB)
│   ├── llm-service.js           AI analysis service
│   └── auth.js                  API key validation
│
├── config/
│   ├── clients.json             Client API keys & settings
│   └── database-mappings.json   Schema mappings per client
│
├── package.json
├── Dockerfile                    For deployment
└── README.md                    Deployment guide
```

---

## 🚀 Deployment Options

### Option 1: Cloud Deploy (Recommended)
```bash
# Deploy to: agent.yourcompany.com
# Clients access via: iframe or script tag
# You maintain: Everything
```

### Option 2: Docker Container
```bash
docker build -t chronic-care-agent .
docker run -p 3000:3000 chronic-care-agent
```

### Option 3: Vercel/Netlify (Easiest)
```bash
# Push to GitHub
# Connect to Vercel
# Auto-deploys on: agent.yourcompany.com
```

---

## 🔐 SaaS Model

**What Client Gets:**
- API key: `client_abc123`
- Embed snippet (10 lines)
- Monthly invoice

**What You Keep:**
- All source code
- Infrastructure
- Updates
- IP
