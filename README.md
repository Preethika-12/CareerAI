🎓 Smart Student Career Recommendation System

An AI-powered web application that helps students discover suitable career paths based on their skills, interests, academic background, and career goals. The system provides personalized career recommendations, structured learning roadmaps, project suggestions, and AI-powered career guidance through an integrated chatbot.

📌 Project Overview

Choosing the right career path is one of the biggest challenges students face. Many students are unaware of the career opportunities available based on their academic qualifications, skills, and interests.

The Smart Student Career Recommendation System aims to solve this problem using Artificial Intelligence and Machine Learning. It analyzes student information and recommends suitable career options using a Machine Learning model.

Additionally, an LLM-powered chatbot provides real-time career guidance, answers student queries, explains career opportunities, and helps students understand the skills required for their desired careers.

🎯 Objectives

- Identify suitable career paths based on students' skills and interests.
- Provide personalized career recommendations using Machine Learning.
- Generate structured learning roadmaps for selected careers.
- Suggest relevant projects to improve practical knowledge.
- Provide instant career guidance through an AI-powered chatbot.
- Help students make informed career decisions.
- Build a scalable and user-friendly career guidance platform.

✨ Key Features

1. Student Profile Management

- Student registration and login.
- Secure authentication using JWT.
- Password encryption using Bcrypt.
- Store and manage student profiles.

2. AI-Based Career Recommendation

- Analyze academic background, skills, and interests.
- Predict suitable career options using the Random Forest algorithm.
- Generate personalized career recommendations.
- Provide relevant career suggestions based on user profiles.

3. Personalized Learning Roadmap

- Recommend essential skills for selected career paths.
- Provide structured learning steps.
- Suggest relevant technologies and learning areas.
- Help students plan their career development.

4. Project Recommendations

- Suggest practical project ideas based on career interests.
- Help students improve technical and problem-solving skills.
- Encourage hands-on learning and portfolio development.

5. AI-Powered Career Chatbot

- Integrated Google Gemini API.
- Real-time AI-based responses.
- Answers career-related questions.
- Explains different career opportunities.
- Provides guidance on skills, technologies, and learning paths.

6. Cloud Deployment

- Deployed on Amazon Web Services (AWS).
- Provides accessible and scalable application hosting.
- Supports reliable access to the platform.

🛠️ Technology Stack

Category| Technologies
Frontend| React.js, JavaScript
UI Framework| Tailwind CSS
Backend| Python, Flask
Database| MongoDB
Machine Learning| Scikit-learn
ML Algorithm| Random Forest
Generative AI| Google Gemini API
Authentication| JWT
Password Security| Bcrypt
Cloud Platform| Amazon Web Services (AWS)

🧠 Machine Learning Approach

The system uses the Random Forest Classification Algorithm to analyze student information and identify suitable career options.

Workflow:

1. Collect student information such as academic background, skills, and interests.
2. Process and prepare the input features.
3. Apply the trained Random Forest model.
4. Predict suitable career categories.
5. Generate personalized career recommendations.
6. Provide relevant learning roadmaps and project suggestions.

🏗️ System Architecture

           STUDENT
              |
              v
       REACT.JS FRONTEND
              |
              v
        FLASK BACKEND
              |
       +------+------+
       |             |
       v             v
  MACHINE        GEMINI API
  LEARNING           |
  MODEL              v
       |         AI CHATBOT
       v
  RANDOM FOREST
       |
       v
  CAREER RECOMMENDATION
       |
       v
  LEARNING ROADMAP
       |
       v
  PROJECT SUGGESTIONS
       |
       v
     MONGODB
       |
       v
   AWS DEPLOYMENT

📂 Project Structure

Smart-Student-Career-Recommendation-System/
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── assets/
│   │   └── App.js
│   └── package.json
│
├── backend/
│   ├── app.py
│   ├── routes/
│   ├── models/
│   ├── ml_model/
│   ├── chatbot/
│   ├── database/
│   └── requirements.txt
│
├── README.md
└── .gitignore

Note: Update the folder structure according to your actual repository.

⚙️ Installation and Setup

Prerequisites

Make sure the following are installed:

- Python 3.x
- Node.js and npm
- MongoDB
- Git

1. Clone the Repository

git clone https://github.com/your-username/Smart-Student-Career-Recommendation-System.git

2. Navigate to the Project Directory

cd Smart-Student-Career-Recommendation-System

3. Backend Setup

cd backend

Install the required Python packages:

pip install -r requirements.txt

Configure the environment variables in a ".env" file:

MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GEMINI_API_KEY=your_gemini_api_key

Start the Flask application:

python app.py

4. Frontend Setup

Open another terminal:

cd frontend

Install dependencies:

npm install

Start the React development server:

npm start

The application will be available at the local development address displayed in your terminal.

🔐 Security Features

- JWT-based user authentication.
- Bcrypt password hashing.
- Environment variables for sensitive credentials.
- Secure database connection configuration.

☁️ Deployment

The application is deployed using Amazon Web Services (AWS) to provide cloud-based hosting, scalability, and accessibility.

🚀 Future Enhancements

- Integration of additional Machine Learning algorithms.
- Resume analysis and skill gap identification.
- Internship and job recommendations.
- Career demand and industry trend analysis.
- Personalized certification recommendations.
- Progress tracking for learning roadmaps.
- Multilingual AI career assistance.

🎯 Applications

- College and university students.
- Higher education institutions.
- Career guidance and counselling centres.
- Students exploring different professional opportunities.
- Educational technology platforms.

💡 Project Impact

The Smart Student Career Recommendation System combines Machine Learning, Generative AI, and Cloud Computing to make career guidance more accessible and personalized.

It helps students understand their strengths, explore career opportunities, identify skill gaps, and follow structured learning paths to achieve their professional goals.

👩‍💻 Developed By

Preethika G

M.Sc. Artificial Intelligence

📜 License

This project is developed for educational and academic purposes. You may add an appropriate open-source license if you intend to distribute or reuse the project.

---
