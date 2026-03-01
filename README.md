# Sajeev Mirthul's Personal Portfolio

A beautiful personal website with a modern UI featuring a Smart Study Resource Recommendation system using Machine Learning.

## Features

- **Modern UI**: Built with React, TailwindCSS, and shadcn/ui components
- **Personal Portfolio**: About, Skills, Projects, and Contact sections
- **Smart Study Recommendations**: ML-powered study resource recommendation system
- **Responsive Design**: Optimized for all devices
- **Beautiful Animations**: Smooth transitions and micro-interactions

## Project Structure

```
portfolio/
├── frontend/          # React frontend application
├── backend/           # FastAPI backend with ML models
├── README.md          # This file
└── package.json       # Project dependencies
```

## Tech Stack

### Frontend
- React 18
- TypeScript
- TailwindCSS
- shadcn/ui
- Lucide Icons
- Framer Motion

### Backend
- Python
- FastAPI
- scikit-learn
- pandas
- numpy
- uvicorn

## Getting Started

### Prerequisites
- Node.js (v18 or higher)
- Python (v3.9 or higher)
- npm or yarn

### Installation

1. Clone the repository
2. Install frontend dependencies:
   ```bash
   cd frontend
   npm install
   ```

3. Install backend dependencies:
   ```bash
   cd backend
   pip install -r requirements.txt
   ```

### Running the Application

1. Start the backend server:
   ```bash
   cd backend
   uvicorn main:app --reload
   ```

2. Start the frontend development server:
   ```bash
   cd frontend
   npm start
   ```

The application will be available at `http://localhost:3000`

## ML Study Recommendation System

The backend includes a sophisticated machine learning system that recommends study resources based on:
- Learning preferences
- Skill level
- Subject interests
- Study patterns

The system uses collaborative filtering and content-based filtering to provide personalized recommendations.

## Author

**Sajeev Mirthul** - Full Stack Developer & ML Enthusiast

## License

This project is licensed under the MIT License.
