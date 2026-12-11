🌴 AI Resume Analyzer

A Tool for Resume Analysis, Predictions and Recommendations

An AI-powered Resume Analyzer that uses Natural Language Processing (NLP) to extract information from resumes, identify skills and keywords, predict suitable job roles, and provide recommendations to help applicants improve their resumes.

---

📌 About the Project

AI Resume Analyzer is a resume analysis tool designed to help students, job seekers, and recruiters understand resume information.

It parses uploaded resumes, extracts important details such as basic information, skills, and keywords, and provides recommendations based on keyword matching.

The system also provides analytics to help organizations understand applicant data and identify popular career fields.

✨ Features

👨‍💻 User / Applicant Features

- Upload and analyze resumes.
- Extract basic information from resumes.
- Identify skills and important keywords.
- Predict suitable job roles and career fields.
- Recommend additional skills.
- Suggest courses and certifications.
- Provide resume improvement tips.
- Display an overall resume score.
- Provide interview and resume guidance videos.

🔐 Admin Features

- View applicant information in tabular format.
- Download applicant data in CSV format.
- View uploaded resumes.
- View user feedback and ratings.
- Analyze applicant information through charts.

📊 Analytics

The system provides visual analytics for:

- User ratings.
- Predicted job roles.
- Experience levels.
- Resume scores.
- User count.
- City, state, and country.

📝 Feedback System

- Users can submit feedback.
- Users can rate the application from 1 to 5.
- View overall ratings.
- Review previous user comments.

---

🛠️ Technology Stack

Component| Technology
Programming Language| Python
Frontend| Streamlit, HTML, CSS, JavaScript
Backend| Python, Streamlit
Database| MySQL
NLP| NLTK, spaCy
Resume Parsing| pyresparser
Data Analysis| Pandas
Data Visualization| Plotly
PDF Processing| pdfminer3

---

📂 Project Structure

AI-Resume-Analyzer/
│
├── App/
│   ├── App.py
│   ├── Courses.py
│   ├── requirements.txt
│   ├── Logo/
│   └── Uploaded_Resumes/
│
├── pyresparser/
│   └── resume_parser.py
│
├── screenshots/
│   ├── admin/
│   ├── feedback/
│   └── user/
│
├── LICENSE
├── README.md
└── RESUME ANALYSER SYNOPSIS.pdf

---

⚙️ Requirements

Install the following software before running the project:

1. Python 3.9.12 or a compatible version.
2. MySQL.
3. Visual Studio Code (recommended).
4. Visual Studio C++ Build Tools.

---

🚀 Installation and Setup

Step 1: Clone the Repository

git clone https://github.com/YOUR-USERNAME/AI-Resume-Analyzer-NLP.git

Step 2: Open the Project Folder

cd AI-Resume-Analyzer-NLP

Step 3: Create a Virtual Environment

python -m venv venvapp

Activate the environment on Windows:

venvapp\Scripts\activate

Step 4: Install Required Packages

cd App
pip install -r requirements.txt

Step 5: Install spaCy Language Model

python -m spacy download en_core_web_sm

Step 6: Configure MySQL Database

- Open MySQL.
- Create a database named "cv".
- Configure your database username and password in "App.py".
- Make sure your MySQL server is running.

Important: Never upload real database passwords or private credentials to a public GitHub repository.

Step 7: Configure Resume Parser

The project includes a customized "resume_parser.py" file inside the "pyresparser" folder.

Follow the original project's setup instructions to configure the parser in your Python environment.

Step 8: Run the Application

Make sure your virtual environment is activated and your terminal is inside the "App" folder.

Run:

streamlit run App.py

The application should open in your web browser.

---

🎯 Project Objectives

- Automate resume information extraction.
- Identify important skills and keywords.
- Help applicants understand their career opportunities.
- Recommend skills and courses for career improvement.
- Support recruiters and colleges in analyzing applicant information.
- Provide useful analytics through data visualization.

---

🔮 Future Scope

- Improve resume parsing accuracy.
- Add more job categories and career recommendations.
- Integrate advanced machine learning models.
- Improve resume scoring and skill matching.
- Add more career guidance features.
- Enhance the user interface and analytics dashboard.

---

📸 Screenshots

The project screenshots are available in the "screenshots/" directory.

Explore the following folders:

- "screenshots/user/" – User interface and resume analysis.
- "screenshots/admin/" – Admin dashboard and analytics.
- "screenshots/feedback/" – Feedback and rating system.

---

🤝 Contributing

Contributions are welcome!

If you want to improve this project:

1. Fork the repository.
2. Create a new branch.
3. Make your changes.
4. Submit a pull request.

---

📄 License

This project includes an MIT License. Refer to the "LICENSE" file for details.

---

🙏 Acknowledgements

This project is based on the open-source AI Resume Analyzer project by Deepak Padhi.

Special acknowledgement to the original project contributors and the developers of:

- pyresparser
- Streamlit
- Python
- NLTK
- spaCy
- Pandas
- Plotly

---

⭐ If you find this project useful, consider giving the repository a star!

AI Resume Analyzer – Analyze Your Resume, Discover Your Potential!
