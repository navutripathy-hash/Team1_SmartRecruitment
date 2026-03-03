🚀 HireSense AI
Explainable Semantic Resume Shortlisting System

HireSense AI is an AI-powered resume screening platform that uses Natural Language Processing and semantic similarity to intelligently rank candidates based on job relevance — with transparent and explainable scoring.

📌 Problem

High-volume recruitment generates hundreds to thousands of resumes per job posting.

Recruiters face:

60–70% of time spent screening resumes

Keyword-based filtering that misses qualified candidates

Inconsistent evaluation standards

Unconscious bias risks

Lack of transparency in candidate rejection

Candidates face:

Automated rejection without feedback

No clarity on missing skills

Poor hiring transparency

Hiring inefficiency increases operational costs and slows business growth.

💡 Solution

HireSense AI replaces keyword filtering with semantic resume intelligence.

The system:

Parses resumes using NLP

Converts resumes and job descriptions into semantic embeddings

Computes contextual similarity

Applies a weighted scoring model

Ranks candidates automatically

Provides explainable insights (matched & missing skills)

No black-box scoring.
No blind keyword rejection.

Transparent. Structured. Data-driven.

🏗️ Architecture Overview
React Frontend
        ↓
FastAPI Backend
        ↓
NLP Processing (spaCy + Embeddings)
        ↓
Scoring Engine
        ↓
MongoDB / PostgreSQL

Single backend service.
Modular internal architecture.
Scalable for future expansion.

🛠️ Tech Stack
🔹 Frontend

React + HTML + CSS

Recruiter dashboard

Resume & Job Description upload

Ranked candidate view

Score breakdown interface

🔹 Backend

Python (FastAPI)

API handling

Resume processing pipeline

Scoring engine

Business logic implementation

Why FastAPI?

High performance

Async support

Built-in request validation

Clean RESTful structure

🔹 Database

MongoDB or PostgreSQL

MongoDB

Flexible schema

Stores parsed resumes as JSON

Suitable for unstructured data

PostgreSQL

Structured relational storage

Tables for users, jobs, resumes, scores

🔹 AI / NLP

spaCy

Extracts skills, experience, education

Converts raw resume text into structured format

SentenceTransformers

Generates semantic embeddings

Enables contextual matching

Scikit-learn

Calculates cosine similarity

Determines relevance score

⚙️ How It Works
Example Role

Python Developer
Required Skills: Python, SQL, Machine Learning, Docker

Step 1 – Job Upload

Recruiter uploads Job Description.
System extracts skills and generates embedding vector.

Step 2 – Resume Upload

Candidate uploads resume.

System:

Converts file to text

Cleans content

Extracts structured information using NLP

Step 3 – Semantic Matching

Resume embedding is compared with Job embedding.

Example:
Cosine Similarity → 0.88

Step 4 – Weighted Score Calculation

Final Score =

Skill Match (40%)

Experience Relevance (30%)

Project Relevance (20%)

Education (10%)

Example Output:

Candidate A
Matched: Python, SQL, ML
Missing: Docker
Final Score: 84%

Step 5 – Ranking Dashboard

Recruiter sees:

Ranked candidate list

Score breakdown

Matched skills

Missing skills

Clear. Transparent. Explainable.

🎯 Key Features

✅ Semantic resume-to-job matching

✅ Explainable AI scoring

✅ Weighted structured evaluation

✅ Clean modular backend architecture

✅ Hackathon-ready MVP with scalability potential
