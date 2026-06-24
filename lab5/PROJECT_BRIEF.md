# Weather Dashboard - Project Brief

**Time Limit**: 30 minutes  
**Challenge Type**: Full-Stack Development

---

## 🎯 Your Mission

Build a full-stack weather dashboard application that displays current weather information for any city in the world.

## 📋 Requirements

### Backend (Server)

Create a backend server that:

- Connects to a public weather API (OpenWeatherMap, WeatherAPI, or Open-Meteo)
- Exposes REST API endpoints for the frontend to consume
- Handles API key management securely using environment variables
- Implements proper error handling for invalid requests

### Frontend (Web Interface)

Create a web interface that:

- Has an input form where users can enter a city name
- Displays weather information in an attractive, easy-to-read format
- Shows at minimum: temperature, weather conditions, humidity, and wind speed
- Works on both desktop and mobile devices (responsive design)
- Updates without requiring a page refresh

### Technical Requirements

- Separate backend and frontend into different directories
- Use environment variables for API keys (never hardcode them!)
- Include proper error handling for invalid cities and API failures
- Create a README with setup and usage instructions

## 🏗️ Project Structure

```
challenge-submission/
├── backend/
│   ├── app.py (or server.js)
│   ├── requirements.txt (or package.json)
│   └── .env.example
├── frontend/
│   ├── index.html
│   ├── styles.css
│   └── app.js
└── README.md
```

## 🚀 Getting Started

### Step 1: Choose Your Stack

- **Python**: Flask or FastAPI for backend
- **Node.js**: Express for backend
- **Frontend**: HTML + CSS + JavaScript (vanilla or framework of your choice)

### Step 2: Get an API Key

Choose one of these free weather APIs:

- **OpenWeatherMap**: https://openweathermap.org/api (1000 calls/day free)
- **WeatherAPI**: https://www.weatherapi.com/ (1M calls/month free)
- **Open-Meteo**: https://open-meteo.com/ (No API key required!)

### Step 3: Build!

You have 30 minutes. Use Bob to help you, but YOU decide:

- How to structure your code
- Which Bob modes to use (Plan, Code, Ask)
- What features to implement
- How to design your UI

## 💡 Success Tips

**DO:**

- Start with Plan mode to design your approach
- Build the backend first, then the frontend
- Test your API endpoints before connecting the frontend
- Use auto-approvals to move quickly
- Keep it simple - MVP first, then add features

**DON'T:**

- Hardcode API keys in your code
- Skip error handling
- Forget to make it responsive
- Overcomplicate the solution

## 🌟 Bonus Features (Optional)

If you finish early, consider adding:

- 5-day weather forecast
- Multiple city comparison
- Temperature unit toggle (Celsius/Fahrenheit)
- Weather icons or emojis
- Save favorite cities
- Dark mode toggle
- Geolocation support
- Interactive charts

## ⏱️ Time Management

Suggested breakdown:

- **3 min**: Planning and API selection
- **3 min**: Project setup
- **8 min**: Backend development
- **10 min**: Frontend development
- **3 min**: Integration and testing
- **3 min**: Documentation

## 📊 What Gets Evaluated

Your solution will be scored on:

- **Backend functionality** (25 points)
- **Frontend functionality** (25 points)
- **Code quality** (20 points)
- **User experience** (15 points)
- **Documentation** (15 points)
- **Bonus features** (up to 25 points)

**Maximum Score**: 125 points

## 🎓 Learning Goals

This challenge tests your ability to:

- Use Bob independently without step-by-step guidance
- Make architectural decisions quickly
- Build a full-stack application under time pressure
- Integrate external APIs
- Create user-friendly interfaces
- Write clear documentation

---

## 🏁 Ready?

**When you're ready to start:**

1. Create your `challenge-submission/` folder
2. Set your timer for 30 minutes
3. Use Bob to help you build!

**Remember**: This is about learning to use Bob effectively. Don't be afraid to ask Bob for help, but make sure YOU understand what's being built.

Good luck! 🚀
