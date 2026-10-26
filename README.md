# 👁️ Vision Assist AI

### AI-Powered Accessibility Through Voice and Vision

Vision Assist AI is an intelligent accessibility web application designed to assist visually impaired people in understanding their surroundings through AI-powered image analysis, voice commands, and conversational assistance.

🌐 **Live Demo:** [Try Vision Assist AI](https://v0-vission-assist-ai-development-5x.vercel.app/)

## ✨ Features

- **🤖 AI Voice Assistant** — Interact with an AI assistant to ask questions and receive helpful responses.
- **📸 Smart Image Analysis** — Capture images and get AI-generated descriptions of objects and surroundings.
- **🎙️ Voice-Controlled Navigation** — Navigate application features using voice commands.
- **🔊 Text-to-Speech** — Listen to AI responses through spoken audio feedback.
- **🗣️ Speech Recognition** — Interact with supported features using voice input.
- **♿ Accessibility Settings** — Customize the experience with accessibility controls, including font-size and contrast options.
- **🚨 Emergency Interface** — Provides an accessible emergency-related interface.
- **📱 Responsive Design** — Designed for convenient use on desktop and mobile devices.
- **🎨 Modern UI** — Features an intuitive interface, visual effects, and smooth animations.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| JavaScript | Application logic and interactivity |
| React | Building interactive user interfaces |
| Tailwind CSS | Styling and responsive layouts |
| Google Gemini AI | AI-powered image analysis and conversational assistance |
| Framer Motion | Animations and visual transitions |
| Lucide React | Icons and interface elements |
| Web Speech API | Browser-based speech recognition and speech synthesis |
| Vercel | Application hosting and deployment |

## 🚀 Getting Started

Follow these steps to run the project locally.

### Prerequisites

- [Node.js](https://nodejs.org/)
- npm
- A Google Gemini API key

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/Vision-Assist-AI.git
```

Replace `YOUR_USERNAME` with your GitHub username.

### 2. Navigate to the project directory

```bash
cd Vision-Assist-AI
```

### 3. Install dependencies

```bash
npm install
```

### 4. Configure environment variables

Create a `.env.local` file in the root directory and add your Google Gemini API key:

```env
GOOGLE_API_KEY=your_google_gemini_api_key
```

Get your API key from [Google AI Studio](https://aistudio.google.com/apikey).

**Important:** Never upload your API key to GitHub or expose it in client-side code. Keep your environment file private.

### 5. Start the development server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

## 🎤 Voice Commands

The application supports voice commands to help users access its main features.

| Voice Command | Action |
|---|---|
| `Smart Navigation` | Opens the navigation interface |
| `Video Analyzer` | Opens the image analysis interface |
| `Voice Assistant` | Opens the AI assistant |
| `Get Started` | Opens the AI assistant |
| `Go Back` | Returns to the previous page |
| `Go Home` | Returns to the home page |

*Voice commands may depend on browser compatibility, microphone permissions, and the currently active interface.*

## 🧠 How It Works

Vision Assist AI combines AI-powered image processing with browser-based speech capabilities.

1. **User Interaction:** Users interact with the application through voice commands, text, or camera input.
2. **Image Capture:** Users capture an image using a supported device camera.
3. **AI Processing:** Image data or chat messages are sent to the application's backend for processing.
4. **Intelligent Response:** Google Gemini AI generates an image description or conversational response.
5. **Voice Feedback:** Responses are displayed on the screen and can be spoken aloud using text-to-speech.

## 🔌 API Endpoints

The application provides backend endpoints for AI-powered functionality.

| Endpoint | Method | Description |
|---|---|---|
| `/api/analyze-image` | POST | Processes images and returns AI-generated descriptions |
| `/api/chat` | POST | Processes user messages and returns AI assistant responses |

These endpoints require a valid Google Gemini API key configured in the environment.

## 📂 Project Structure

```text
Vision-Assist-AI/
├── app/
│   ├── api/
│   │   ├── analyze-image/
│   │   └── chat/
│   ├── gpt/
│   ├── scan/
│   ├── page
│   ├── layout
│   └── globals.css
├── components/
│   ├── ui/
│   ├── accessibility-panel
│   ├── accessibility-provider
│   ├── emergency-button
│   ├── feature-card
│   └── theme-provider
├── hooks/
│   ├── use-speech-recognition
│   └── use-speech-synthesis
├── lib/
│   ├── gemini-service
│   └── utils
├── public/
├── package.json
└── README.md
```

## 🔐 Environment Variables

| Variable | Description | Required |
|---|---|---|
| `GOOGLE_API_KEY` | Google Gemini API key for AI features | Yes |

Keep all API credentials secure. For deployment, configure environment variables in your hosting provider's project settings.

## 🌍 Deployment

Vision Assist AI is deployed on Vercel.

To deploy your own instance:

1. Push the project to a GitHub repository.
2. Import the repository into [Vercel](https://vercel.com/).
3. Configure the required environment variables.
4. Deploy the application.
5. Test the AI assistant, image analysis, camera, and voice features.

**Live Website:** [https://v0-vission-assist-ai-development-5x.vercel.app/](https://v0-vission-assist-ai-development-5x.vercel.app/)

## ♿ Accessibility & Safety

Vision Assist AI aims to make technology more accessible. However, AI-generated descriptions and guidance may contain errors.

- Camera and microphone features require user permission.
- Speech functionality depends on browser and device support.
- Image analysis may miss objects, obstacles, or environmental hazards.
- Do not rely exclusively on AI when crossing roads or navigating dangerous environments.
- The emergency interface does not necessarily contact emergency services unless an appropriate integration is configured.

## 🔮 Future Enhancements

- Real-time obstacle detection and video analysis.
- Navigation assistance with mapping and location services.
- Emergency contact integration.
- Multilingual voice assistance.
- Improved offline accessibility.
- Enhanced screen-reader and keyboard navigation.
- Further testing with visually impaired users.

## 🤝 Contributing

Contributions, ideas, and bug reports are welcome!

1. Fork the repository.
2. Create a new branch:

   ```bash
   git checkout -b feature/your-feature
   ```

3. Make your changes and commit them:

   ```bash
   git commit -m "Add your feature"
   ```

4. Push your branch:

   ```bash
   git push origin feature/your-feature
   ```

5. Open a pull request.

## 📄 License

No license has been specified yet. Consider adding a `LICENSE` file to explain how others may use, modify, and distribute the project.

---

### ❤️ Our Mission

To make everyday technology more inclusive by combining artificial intelligence, voice interaction, and visual understanding.

**Explore the live project:** [Vision Assist AI](https://v0-vission-assist-ai-development-5x.vercel.app/)

