# Lab 5: The Bob Challenge - Build Your Own API Integration

## 🎯 Challenge Overview

**Time Limit**: 30 minutes  
**Difficulty**: Intermediate to Advanced  
**Type**: Open-ended Challenge (No step-by-step prompts provided!)

Unlike Labs 1-4 which guide you through specific tasks, this challenge tests your ability to use Bob independently to solve a real-world problem. You'll need to decide which modes to use, how to structure your approach, and how to leverage Bob's capabilities effectively.

## 🎪 The Challenge

**Build a Full-Stack Weather Dashboard**

Create a weather dashboard application with both a backend API and a web frontend that integrates with a public weather API and provides useful weather information with data visualization.

### What You Must Deliver

Your solution must include:

1. **Backend API** - Server that connects to a weather API and exposes endpoints
   - Connect to a public weather API (OpenWeatherMap, WeatherAPI, or similar)
   - Create REST API endpoints for weather data
   - Handle API key management securely
   - Implement error handling and validation

2. **Frontend Web Interface** - Interactive web UI for weather display
   - HTML/CSS/JavaScript interface
   - Form to input city names
   - Display weather data with visual elements
   - Responsive design (works on mobile and desktop)
   - Real-time updates without page refresh

3. **Data Processing** - Parse and format weather data meaningfully

4. **Error Handling** - Handle invalid cities, API errors, and network issues gracefully

5. **Documentation** - README explaining how to run and use your application

### Technology Stack Options

Choose your preferred stack:

**Option 1: Python Backend + Vanilla JS Frontend**

- Backend: Flask/FastAPI
- Frontend: HTML + CSS + JavaScript (fetch API)

**Option 2: Node.js Full Stack**

- Backend: Express.js
- Frontend: HTML + CSS + JavaScript (or React/Vue if you prefer)

**Option 3: Your Choice**

- Any backend framework you're comfortable with
- Any frontend framework or vanilla JS
- Justify your technology choices!

## 🚀 Getting Started

### Step 1: Choose Your API

Popular free weather APIs:

- **OpenWeatherMap** - https://openweathermap.org/api (Free tier: 1000 calls/day)
- **WeatherAPI** - https://www.weatherapi.com/ (Free tier: 1M calls/month)
- **Open-Meteo** - https://open-meteo.com/ (No API key required!)

### Step 2: Plan Your Approach

Think about:

- Which Bob mode should you start with? (Plan? Code? Ask?)
- What's your project structure?
- How will you handle API keys securely?
- What libraries will you need?

### Step 3: Build!

Use Bob to help you, but YOU decide:

- What to ask Bob
- Which modes to use
- How to structure your code
- What features to implement

## 📋 Submission Requirements

Create a folder named `challenge-submission/` with:

```
challenge-submission/
├── README.md                 # Your documentation
├── backend/                  # Backend server code
│   ├── app.py               # Main server file (Python)
│   ├── server.js            # OR Node.js server
│   ├── requirements.txt     # Python dependencies
│   ├── package.json         # OR Node.js dependencies
│   └── .env.example         # Environment variables template
├── frontend/                 # Frontend web interface
│   ├── index.html           # Main HTML file
│   ├── styles.css           # Styling
│   ├── app.js               # Frontend JavaScript
│   └── assets/              # Images, icons, etc.
└── screenshots/             # Screenshots of your app
    ├── desktop-view.png
    └── mobile-view.png
```

## 💡 Tips for Success

### DO:

- ✅ Start with Plan mode to design your approach
- ✅ Use Ask mode when you're unsure about API documentation
- ✅ Leverage auto-approvals for rapid iteration
- ✅ Test frequently as you build
- ✅ Handle errors from the start
- ✅ Keep your code organized

### DON'T:

- ❌ Copy-paste code without understanding it
- ❌ Hardcode API keys in your code
- ❌ Skip error handling
- ❌ Forget to test on both desktop and mobile
- ❌ Neglect the frontend design
- ❌ Forget to document your work
- ❌ Overcomplicate - simple solutions are often best

## 🎓 Learning Objectives

This challenge tests your ability to:

- **Independently use Bob** without step-by-step guidance
- **Make architectural decisions** about code structure
- **Integrate external APIs** with proper error handling
- **Create user-friendly tools** with good UX
- **Document your work** clearly
- **Work under time pressure** effectively

## 📚 Resources

### API Documentation

- OpenWeatherMap API Docs: https://openweathermap.org/api
- WeatherAPI Docs: https://www.weatherapi.com/docs/
- Open-Meteo Docs: https://open-meteo.com/en/docs

### Helpful Libraries

**Python Backend:**

- `flask` or `fastapi` - Web framework
- `requests` - HTTP requests
- `python-dotenv` - Environment variables
- `flask-cors` - CORS support

**Node.js Backend:**

- `express` - Web framework
- `axios` - HTTP requests
- `dotenv` - Environment variables
- `cors` - CORS middleware

**Frontend (All Stacks):**

- Vanilla JavaScript with `fetch` API
- CSS frameworks: Bootstrap, Tailwind, or custom CSS
- Chart libraries: Chart.js, D3.js (for bonus features)
- Icons: Font Awesome, weather-icons

## 🔍 Example Output (Inspiration Only!)

### Desktop View

```
┌─────────────────────────────────────────────────────────┐
│                  Weather Dashboard                      │
└─────────────────────────────────────────────────────────┘

  Search: [San Francisco          ] [Get Weather]

┌─────────────────────────────────────────────────────────┐
│           Weather in San Francisco, US                  │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  🌤️  Partly Cloudy                    18°C / 64°F      │
│                                                         │
│  💧 Humidity:       65%        🌅 Sunrise:  06:42 AM   │
│  💨 Wind:          12 km/h     🌇 Sunset:   07:28 PM   │
│  👁️  Visibility:    10 km                              │
│                                                         │
│  ─────────────── 5-Day Forecast ───────────────        │
│  Mon  Tue  Wed  Thu  Fri                               │
│  ☀️    🌤️   ⛅   🌧️   ⛈️                                │
│  20°  18°  16°  14°  15°                               │
│                                                         │
└─────────────────────────────────────────────────────────┘

Last updated: 2026-05-20 14:25:00
```

### Mobile View

```
┌──────────────────────┐
│  Weather Dashboard   │
├──────────────────────┤
│ [San Francisco    ]  │
│ [Get Weather]        │
├──────────────────────┤
│ San Francisco, US    │
│                      │
│      🌤️              │
│   Partly Cloudy      │
│                      │
│      18°C            │
│                      │
│ 💧 65%  💨 12 km/h   │
│                      │
│ 🌅 06:42  🌇 19:28   │
└──────────────────────┘
```

## ⏱️ Time Management

Suggested time allocation for 30 minutes:

- **3 min** - Planning and API selection
- **3 min** - Project setup (backend + frontend structure)
- **8 min** - Backend API development
- **10 min** - Frontend UI development
- **3 min** - Integration and error handling
- **3 min** - Documentation and testing

## 🎯 Success Criteria

**Minimum Viable Solution:**

- Backend API connects to weather service
- Frontend displays weather data
- Basic city search works
- Has basic error handling
- Includes README

**Good Solution:**

- All of above, plus:
- Clean separation of backend/frontend
- Responsive design
- Nice UI with visual elements
- Comprehensive error handling
- Good documentation

**Excellent Solution:**

- All of above, plus:
- Multiple bonus features
- Professional UI/UX design
- Interactive elements
- Excellent code quality
- Comprehensive documentation

**Outstanding Solution:**

- All of above, plus:
- Advanced features (charts, favorites, alerts)
- Exceptional design
- Mobile-optimized
- Production-ready code

## 🤔 Reflection Questions (Post-Challenge)

After completing the challenge, reflect on:

1. **Bob Usage**: Which modes did you use most? Why?
2. **Challenges**: What was the hardest part?
3. **Time Management**: Did you finish in 30 minutes?
4. **Learning**: What did you learn about using Bob independently?
5. **Improvements**: What would you do differently next time?

## 🏁 Ready to Start?

**Remember**:

- No step-by-step prompts provided
- YOU decide how to use Bob
- Creativity and problem-solving are key
- Time limit: 30 minutes
- Have fun! 🎉

**When you're ready, create your `challenge-submission/` folder and begin!**

---

**Good luck, and may the best Bob user win! 🚀**
