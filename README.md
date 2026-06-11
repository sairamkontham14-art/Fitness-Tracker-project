**Sai Ram Kontham-(RA2311003050299)**

**Smart Fitness Tracker 🏋️‍♂️💡**
**Overview**
The Smart AI-Based Health Fitness Tracker is a web-based application designed to provide intelligent health monitoring, personalized fitness guidance, and gamified user engagement. It empowers students, professionals, and health-conscious individuals to track their fitness progress, receive localized diet/workout recommendations, and stay motivated through gamification.

**✨ Features**
User Authentication: Secure registration/login with role-based access (admin/user).

Health Profile Setup: Enter height, weight, age, gender, and fitness goals.

Health Analytics: Automatic BMI & BMR calculation, calorie estimation.

Personalized Recommendations:

Indian diet plans tailored to fitness goals.

Goal-based workout plans.

Progress Tracking: Weight logs with Chart.js visualizations.

Gamification: Streaks, XP points, and badges (Bronze/Silver/Gold).

Admin Dashboard: Monitor user statistics, average BMI, and engagement trends.

**🛠️ Tech Stack**
Backend: Flask (Python)

Frontend: Bootstrap 5, Jinja2 Templates, Chart.js

Database: SQLite (development), PostgreSQL (production-ready)

Security: PBKDF2-SHA256 password hashing, session validation

**📐 System Architecture**
Server Layer: Flask routes for authentication, analytics, recommendations, tracking, and admin panel.

Client Layer: Responsive UI with Bootstrap and Chart.js visualizations.

Data Layer: SQLite/PostgreSQL for user profiles, weight logs, and gamification data.

**📊 Project Metrics**
Function Point Analysis: ~106 FP

COCOMO Estimation: ~22 person-months, 3 developers, ~8 months timeline

LOC Estimate: ~8,000 lines of code

**🚀 Project Plan**
Requirements & Research → System Design → Backend → Frontend → Gamification/Admin → Testing → Deployment → Release

Agile methodology with iterative improvements and continuous feedback.

**👥 Team Members**
Sai Ram Kontham – Team Lead, Developer, Architect

Fathima Hashim – Developer, Tester, Designer

Teesha Patel – Developer, Tester, Designer

**📌 Requirements**
Functional
User registration/login

Health profile setup

BMI/BMR calculation

Personalized diet/workout plans

Weight logging & visualization

Gamification (XP, streaks, badges)

Admin monitoring

Non-Functional
Responsive UI (Bootstrap 5)

Secure password hashing

Scalable architecture

High availability & maintainability

Hardware
User: ≥4GB RAM, 2.0GHz CPU, 10 Mbps internet

Server: ≥8GB RAM, Python 3.8+, reliable storage

**📷 UML & ER Models**
Use Case Diagram: User/Admin interactions

ER Diagram: Users ↔ Weight Logs (1:N relationship)

Domain Class Diagram: User, HealthProfile, HealthMetrics, DietPlan, WorkoutPlan, GamificationProfile, AdminDashboard

**✅ Testing**
Control Flow Graphs & Cyclomatic Complexity analysis

Manual & automated test suites

Unit, integration, and user acceptance testing

**📖 Conclusion**
The Smart Fitness Tracker integrates health analytics, personalized recommendations, gamification, and admin monitoring into a single platform. It addresses the shortcomings of existing fitness apps by offering localized diet support, transparency in health metrics, and engaging features to improve long-term adherence.

**📚 References**
BMI & BMR formulas (Mifflin-St Jeor equation)

Agile vs Waterfall methodology comparisons

Chart.js documentation

Flask & Bootstrap official docs
