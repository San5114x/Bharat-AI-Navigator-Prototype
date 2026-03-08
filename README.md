
# Bharat-AI-Navigator-Prototype
=======
🇮🇳 Karnataka Government Schemes Portal

An AI-powered multilingual portal that helps citizens discover, understand, and access 3,400+ government welfare schemes across India.

The platform combines AI explanations, multilingual translation, text-to-speech, and intelligent search to make government programs accessible to everyone.

Inspired by real public platforms such as Seva Sindhu and Digital India services.

⸻

🌐 Live Demo

Frontend hosted on AWS CloudFront.
🚀 **Live Demo:**  
https://dfouxqp2s0g8o.cloudfront.net

An AI-powered portal that helps citizens discover government welfare schemes in simple language with multilingual support and voice assistance.

Features available in the demo:
	•	Browse 3400+ schemes
	•	AI explanation of schemes
	•	Multilingual translation
	•	Voice assistant (Text-to-Speech)
	•	AI scheme finder
	•	Application status tracker
	•	District office locator

⸻

📸 Screenshots

Portal Homepage
<img width="100%" alt="portal" src="docs/Homepage.png">

Scheme Details + AI Explanation
<img width="100%" alt="scheme" src="docs/scheme.png">

AI Scheme Finder
<img width="100%" alt="ai finder" src="docs/ai-finder.png">


🚀 Features

📚 1. Browse 3400+ Government Schemes

Users can explore a large database of welfare programs.

Categories include:
	•	🌾 Agriculture
	•	🎓 Education
	•	🏥 Health
	•	🏠 Housing
	•	👩 Women & Child
	•	🤝 Social Welfare
	•	👷 Labour & Skills

Each scheme displays:
	•	Description
	•	Benefits
	•	Eligibility
	•	Application steps
	•	Required documents

⸻

🔍 2. Smart Search & Filters

Users can find schemes using multiple filters.

Filter options:
	•	Department
	•	Level (State / Central)
	•	Category
	•	Keyword search

Search checks:
	•	Scheme name
	•	Description
	•	Benefits
	•	Eligibility
	•	Tags

⸻

🤖 3. AI Scheme Explanation

Government scheme descriptions are often complex.

The platform uses AI to generate simple explanations.

Example:

Original text:

“Sub-component under Welfare and Relief for Fishermen During Lean Seasons…”

AI explanation:

“This scheme provides financial assistance to families of fishermen who go missing while fishing.”

This makes schemes easier to understand for citizens.

⸻

🌍 4. Multilingual Translation

The portal supports multiple Indian languages:
	•	English
	•	Kannada
	•	Hindi
	•	Tamil
	•	Telugu
	•	Malayalam

Users can switch languages to view translated scheme details.

⸻

🔊 5. Voice Assistance (Text-to-Speech)

Users can listen to scheme details using speech synthesis.

Voice features include:
	•	Read scheme cards
	•	Read scheme details
	•	Read AI explanations

Built using the Web Speech API.

⸻

🧠 6. AI Scheme Finder

Users can describe their situation and receive scheme suggestions.

Examples:

“Farmer with small land”
“Student scholarship for poor family”
“Financial support for widows”

AI analyzes the request and recommends relevant schemes.

⸻

📊 7. Application Status Tracker

Users can track applications using an ID.

Example ID:

KAR-2025-AGRI-001234

Status stages:
	•	Submitted
	•	Received
	•	Under Review
	•	Approved
	•	Disbursed

⸻

🗺 8. District Office Locator

The portal includes a map of government offices across Karnataka.

Users can:
	•	Search districts
	•	View office details
	•	Get contact numbers
	•	Find office hours

⸻

🏗 Architecture

The project uses a serverless architecture on AWS.

User
↓
CloudFront CDN
↓
S3 Static Website
↓
API Gateway
↓
AWS Lambda
↓
OpenAI API

Benefits:
	•	Scalable
	•	Low cost
	•	Serverless
	•	Fast global delivery

⸻

🛠 Tech Stack

Frontend
	•	HTML
	•	CSS
	•	JavaScript
	•	PapaParse (CSV parsing)

AI
	•	OpenAI API
	•	AI explanations
	•	AI translation
	•	AI recommendations

Speech
	•	Web Speech API
	•	Speech Synthesis

Cloud Infrastructure
	•	AWS S3
	•	AWS CloudFront
	•	AWS API Gateway
	•	AWS Lambda

📂 Project Structure
project
│
├── index.html
├── updated_data.csv
├── README.md
│
├── docs
│   ├── homepage.png
│   ├── scheme.png
│   └── ai-finder.png
│
└── assets

📊 Dataset

The system uses a dataset of 3400+ government schemes.

Dataset fields:

scheme_name
slug
details
benefit
eligibility
application
documents
level
schemeCategory
tags

The dataset is loaded dynamically using PapaParse.

⸻

☁ Deployment

Steps used to deploy:
	1.	Upload frontend files to Amazon S3
	2.	Enable static website hosting
	3.	Create CloudFront distribution
	4.	Configure API Gateway endpoints
	5.	Deploy Lambda functions

This enables a fully serverless architecture.

⸻

🧩 Problems Solved During Development

Several technical issues were resolved:
	•	Incorrect dataset field mappings
	•	CloudFront caching old builds
	•	AI explanation failures with empty descriptions
	•	Translation not updating English content
	•	Duplicate filtering functions
	•	Search inconsistencies

These fixes improved stability and performance.

⸻

🔮 Future Improvements

Possible upgrades:
	•	Authentication system
	•	Real government API integration
	•	Personalized scheme recommendations
	•	Mobile app version
	•	Offline application support
	•	AI eligibility checker

⸻

💡 Why This Project Matters

Many citizens are unable to access government schemes due to:
	•	Complex language
	•	Lack of awareness
	•	Language barriers
	•	Accessibility issues

This portal demonstrates how AI + multilingual support + voice assistance can make public services more inclusive and accessible.

⸻

📜 License

MIT License

------------------------------------------------------------------------⭐ If you found this project useful, consider starring the repository!
------------------------------------------------------------------------
>>>>>>> c859e0d (Initial commit - Bharat AI Navigator)
