# ⚔️ DSA Interview Coach

A personal DSA mock interview environment — powered by Claude AI.  
Problem sessions, concept tests, analytics, and PDF export. All in one HTML file.

---

## 🚀 Setup (3 steps)

### 1. Clone the repo
```bash
git clone https://github.com/Garvit-png/dsa-coach.git
cd dsa-coach
```

### 2. Add your API key
```bash
cp config.example.js config.js
```
Open `config.js` and replace the placeholder with your real key:
```js
window.ANTHROPIC_API_KEY = "sk-ant-YOUR_REAL_KEY_HERE";
```
Get your key at → https://console.anthropic.com/

### 3. Open the app
```bash
# Just open index.html in your browser — no server needed
open index.html        # macOS
start index.html       # Windows
xdg-open index.html    # Linux
```

---

## 🎯 Features

| Feature | How to use |
|---|---|
| **Problem Session** | Select "Problem Session" mode, paste any LeetCode/Codeforces problem |
| **Brute → Optimal flow** | Submit brute force first, coach reviews, then asks you to optimize |
| **Hints on demand** | Click 💡 Hint button only when stuck — just like a real interview |
| **Concept Test** | Enter topics in sidebar → click "Start Concept Test" |
| **Analytics** | Switch to Analytics tab after concept sessions |
| **PDF Export** | Click "⬇ Export PDF" — saves all questions + session log |

---

## 📁 File Structure

```
dsa-coach/
├── index.html          # Full app (single file)
├── config.js           # Your API key (gitignored ⛔)
├── config.example.js   # Safe template to copy
├── .gitignore          # Keeps config.js out of git
└── README.md
```

---

## ⚠️ Security Note

`config.js` is in `.gitignore` — it will **never** be committed.  
Never paste your API key directly in `index.html` or push it to GitHub.

---

## 🛠 Built With

- Vanilla HTML/CSS/JS — zero dependencies, zero build step
- [Claude API](https://anthropic.com) — `claude-sonnet-4-20250514`
- [jsPDF](https://github.com/parallax/jsPDF) — PDF export

---

Made for daily DSA grind. No excuses. 🔥
