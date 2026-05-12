# FitAi - AI-Powered Fitness Website

FitAi is a comprehensive fitness platform leveraging artificial intelligence to create personalized workout plans, offer nutritional guidance, and help users locate fitness resources near them. Built with vanilla JavaScript and modern web technologies, FitAi provides an intuitive interface for fitness enthusiasts of all levels.

## 🚀 Features

- **Personalized Workout Plans**: Generate custom fitness routines based on your goals, experience level, fitness history, and preferences. Each plan includes warm-up, main workout, and cool-down sections.
- **AI Fitness Assistant**: Chat with our intelligent AI chatbot powered by Groq to get real-time fitness advice, answer health questions, and receive personalized coaching.
- **Gym & Fitness Locator**: Find fitness facilities, gyms, parks, and outdoor workout spaces near you using TomTom Maps API with real-time location services.
- **Exercise Video Demonstrations**: Upload your generated workout plan PDF to view video demonstrations of exercises with detailed instructions.
- **Mobile-Responsive Design**: Fully responsive interface that works seamlessly on desktop, tablet, and mobile devices.
- **PDF Export**: Download your personalized workout plans as professionally formatted PDF documents for offline access.
- **Demo Videos**: Watch exercise demonstrations from video sources to ensure proper form and technique.

## 🛠️ Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript (ES6+)
- **Styling**: Tailwind CSS, Bootstrap components
- **Maps & Location**: TomTom Maps API v6
- **AI/Chat**: Groq API (LLaMA 2 70B)
- **Search**: Serper API for web search
- **PDF Generation**: jsPDF for document creation
- **Animations**: Animate.css for smooth transitions
- **Deployment**: Vercel (serverless functions)

## 📋 Project Structure

```
fitaifinal-main/
├── index.html              # Home page
├── generate.html           # Workout plan generator
├── demos.html              # Exercise video demonstrations
├── chatbot.html            # AI fitness chatbot
├── locate.html             # Gym & fitness locator
├── about.html              # About FitAi
├── contact.html            # Contact form
├── events.html             # Fitness events
├── script.js               # Main application logic
├── plan.js                 # Workout plan generation & PDF export
├── demos.js                # Exercise video demo functionality
├── contact.js              # Contact form handling
├── locate.js               # Map locator functionality
├── utils.js                # Utility functions
├── config.js               # Configuration settings
├── styles.css              # Global styles
├── css/                    # Component-specific stylesheets
│   ├── common.css
│   ├── index.css
│   ├── generate.css
│   ├── demos.css
│   ├── chatbot.css
│   └── ...
└── package.json            # Project dependencies

```

## 🔧 Setup & Installation

### Prerequisites
- Node.js (for local development/testing)
- API Keys for:
  - TomTom Maps API
  - Groq API
  - Serper API

### Local Development

1. **Clone the repository**
   ```bash
   git clone https://github.com/Param031010/FitAi.git
   cd FitAi
   ```

2. **Set up environment variables**
   ```bash
   cp .env.example .env
   ```
   Edit `.env` and add your API keys:
   ```
   TOMTOM_API_KEY=your_tomtom_key_here
   GROQ_API_KEY=your_groq_key_here
   SERPER_API_KEY=your_serper_key_here
   ```

3. **Open in browser**
   - Open `index.html` directly in your browser, or
   - Use a local server (recommended):
     ```bash
     python -m http.server 8000
     # or
     npx http-server
     ```

## 🚀 Deployment

### Vercel Deployment (Recommended)

1. **Push to GitHub** (Already configured)

2. **Create Vercel Project**
   - Go to [Vercel](https://vercel.com)
   - Click "New Project"
   - Select this repository
   - Click "Import"

3. **Configure Environment Variables**
   In the Vercel dashboard, go to Settings → Environment Variables and add:
   - `TOMTOM_API_KEY`: Your TomTom Maps API key
   - `GROQ_API_KEY`: Your Groq API key
   - `SERPER_API_KEY`: Your Serper API key

4. **Deploy**
   - Click "Deploy"
   - Your site will be live at `https://fitai.vercel.app` (or custom domain)

### Environment Variable Setup

Make sure these environment variables are configured in your deployment platform:

| Variable | Purpose | Provider |
|----------|---------|----------|
| `TOMTOM_API_KEY` | Maps and location services | [TomTom Developer](https://developer.tomtom.com) |
| `GROQ_API_KEY` | AI chat and fitness advice | [Groq Console](https://console.groq.com) |
| `SERPER_API_KEY` | Web search integration | [Serper API](https://serper.dev) |

## 📱 Pages & Features

### Home (index.html)
- Welcome screen with feature overview
- Quick links to all major features
- User testimonials and statistics

### Generate Workout Plan (generate.html)
- Form-based workout plan generator
- Input fields for:
  - Fitness goals
  - Experience level
  - Available equipment
  - Preferred exercises
  - Sleep and stress levels
- AI-powered plan generation using Groq API
- PDF download functionality

### Demo Videos (demos.html)
- Upload your generated PDF workout plan
- View exercise demonstration videos
- Exercise descriptions and form tips

### AI Chatbot (chatbot.html)
- Real-time chat with AI fitness assistant
- Conversation history
- Fitness tips and health advice
- Powered by Groq's LLaMA model

### Gym Locator (locate.html)
- Interactive map view
- Search for gyms, parks, fitness facilities
- Real-time location tracking
- TomTom Maps integration

### About (about.html)
- Information about FitAi
- Mission and vision
- Team information

### Contact (contact.html)
- Contact form
- Support information
- Email integration

## 🔐 Security

- **No hardcoded API keys** in source code
- API keys loaded from environment variables
- All sensitive data handled server-side
- CORS-compatible API calls

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📝 License

Copyright © 2025 FitAi. All rights reserved.

## 📧 Support

For support, email us at support@fitai.com or open an issue on GitHub.

---

**Made with ❤️ by FitAi Team**
