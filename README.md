# AI Focus Tracker — AI-Powered Attention Monitoring

AI Focus Tracker is an intelligent application designed to monitor attention and focus in real time using computer vision, facial landmark detection, and machine learning.

The project combines facial analysis, attention indicators, and AI-powered productivity tools to help users better understand their focus patterns and improve their work habits.

## 🎯 Project Objectives

- Monitor visual attention using a webcam.
- Detect facial landmarks and analyze eye-related indicators.
- Estimate focus-related behavior using computer vision.
- Track attention metrics over time.
- Provide AI-powered meeting summaries.
- Present useful insights through an interactive web interface.

## 🚀 Key Features

### 1. Real-Time Attention Tracking

The application uses computer vision to analyze webcam input and extract facial information relevant to attention monitoring.

Features include:
- Face detection and facial landmark tracking.
- Eye Aspect Ratio (EAR) calculation.
- Estimation of eye closure and blink-related indicators.
- Real-time processing of visual information.
- Monitoring of focus-related metrics.

### 2. Computer Vision and Machine Learning

AI Focus Tracker combines computer vision techniques and machine learning models to support attention analysis.

The project uses:
- **MediaPipe Face Mesh** for facial landmark detection.
- **TensorFlow/Keras** for deep learning components.
- **Eye Aspect Ratio (EAR)** for eye-related measurements.
- **Python** for computer vision and model processing.

### 3. Focus Analytics

The application transforms visual measurements into indicators that help users understand their attention patterns.

Potential insights include:
- Attention-related metrics.
- Eye activity indicators.
- Focus trends during a session.
- Summaries of collected session data.

These indicators are intended to support self-awareness and productivity, rather than provide a medical or psychological diagnosis.

### 4. AI-Powered Meeting Summaries

The project also integrates generative AI capabilities to help users work more efficiently with meeting information.

Depending on the configured workflow, this feature can support:
- Summarizing meeting content.
- Extracting key discussion points.
- Identifying important takeaways.
- Organizing information for later review.

### 5. Interactive Web Interface

The frontend provides an interface for interacting with the tracking system and presenting relevant information.

The web application is built with Next.js and can integrate with backend services for data processing, analytics, and AI-powered features.

---

## 🏗️ Architecture Overview

AI Focus Tracker combines computer vision, machine learning, backend services, and a web interface.

The main components include:

1. **Computer Vision Layer:** Processes webcam input and extracts facial landmarks.
2. **Machine Learning Layer:** Supports focus-related analysis and visual classification.
3. **Backend Layer:** Handles application logic, data processing, and communication between components.
4. **Database Layer:** PostgreSQL for storing supported application data and metrics.
5. **Generative AI Layer:** Groq API for AI-powered functionality, including meeting summaries.
6. **Frontend Layer:** Next.js for the interactive user interface.

The exact integration between these components depends on the configuration of each module.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | Next.js, React, TypeScript |
| Programming Languages | Python, TypeScript, JavaScript |
| Computer Vision | MediaPipe, OpenCV |
| Deep Learning | TensorFlow, Keras |
| Generative AI | Groq API, Large Language Models |
| Database | PostgreSQL |
| Styling | Based on the project's frontend configuration |
| Version Control | Git, GitHub |

---

## 📂 Project Structure

The repository contains the application source code and configuration required for development.

Typical Next.js components may include:

- `app/` — Application routes and pages.
- `public/` — Static assets.
- `package.json` — JavaScript dependencies and scripts.
- `next.config.*` — Next.js configuration.
- `tsconfig.json` — TypeScript configuration.

Additional Python scripts, machine learning models, backend services, and database components may be organized in separate directories depending on the repository structure.

---

## ⚙️ Getting Started

### Prerequisites

- Node.js and npm.
- Git.
- Python, if the computer vision or machine learning components are included in the local setup.
- Access to a webcam for real-time tracking features.

### 1. Clone the Repository

```bash
git clone https://github.com/ghofranekhadhar/AI-Focus-Tracker.git
cd AI-Focus-Tracker
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

If the application uses external services or API keys, create a `.env.local` file in the project root and configure the variables required by your implementation.

Never commit API keys, database credentials, or other secrets to GitHub.

### 4. Run the Development Server

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

The application will reload automatically when you modify supported source files.

**Note:** These instructions cover the Next.js frontend. If the complete application requires a separate Python backend, database, or AI service, start those components according to their respective setup instructions.

---

## 🔬 Technical Highlights

- Real-time facial landmark processing.
- Eye-related measurements using EAR.
- Integration of computer vision and deep learning.
- Web application development with Next.js.
- Integration of generative AI services.
- Data-driven monitoring of focus-related indicators.

---

## 🔐 Privacy and Responsible Use

Because the application may process webcam images and facial information, responsible data handling is important.

Recommended practices include:
- Requesting camera permission before accessing webcam input.
- Explaining how visual information is processed.
- Avoiding unnecessary storage of raw webcam footage.
- Protecting stored metrics and personal information.
- Keeping API keys and database credentials private.
- Treating focus estimates as approximate indicators rather than definitive judgments about a person's attention.

---

## 🔮 Future Improvements

Potential enhancements include:

- More robust attention estimation under different lighting conditions.
- Improved model evaluation across different environments.
- Historical dashboards for focus-session analysis.
- Personalized productivity insights.
- Enhanced meeting summaries and action-item extraction.
- Better integration between the frontend and computer vision services.
- Automated testing and deployment.

---

## 📄 License

Specify a license if you intend to distribute the project for reuse. Without an explicit license, the default copyright rules generally apply.

---

**AI Focus Tracker** explores the intersection of computer vision, machine learning, generative AI, and software development to create practical tools for attention awareness and productivity.
