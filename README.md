# Hey, I'm Mowli 👋

**Applied Computing (FinTech)** undergraduate at **Singapore Institute of Technology**, with a strong interest in payments, web3 and data-driven finance.

I build full-stack applications and data-driven projects that turn complex data into clear decisions, from flagging fraudulent payments to helping home buyers compare flats.

💼 Previously a **Full-Stack Mobile Developer** at BevEat and an **AI/AR Developer Intern** at SICK.

## 🛠 Tech Stack

**Languages**

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/-SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![Java](https://img.shields.io/badge/-Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![JavaScript](https://img.shields.io/badge/-JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Dart](https://img.shields.io/badge/-Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![PHP](https://img.shields.io/badge/-PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![C](https://img.shields.io/badge/-C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![HTML](https://img.shields.io/badge/-HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/-CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

**Data & Machine Learning**

![XGBoost](https://img.shields.io/badge/-XGBoost-189FDD?style=flat-square&logoColor=white)
![PySpark](https://img.shields.io/badge/-PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white)
![Hive](https://img.shields.io/badge/-Hive-FDEE21?style=flat-square&logo=apachehive&logoColor=black)
![pandas](https://img.shields.io/badge/-pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![TensorFlow](https://img.shields.io/badge/-TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![Streamlit](https://img.shields.io/badge/-Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)

**Backend, Databases & Cloud**

![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MongoDB](https://img.shields.io/badge/-MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white)
![MySQL](https://img.shields.io/badge/-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![AWS](https://img.shields.io/badge/-AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![GCP](https://img.shields.io/badge/-Google%20Cloud-4285F4?style=flat-square&logo=googlecloud&logoColor=white)
![Docker](https://img.shields.io/badge/-Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

**Frontend & Tools**

![React](https://img.shields.io/badge/-React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/-Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white)
![Tailwind](https://img.shields.io/badge/-Tailwind-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![Flutter](https://img.shields.io/badge/-Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Bootstrap](https://img.shields.io/badge/-Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white)
![Unity](https://img.shields.io/badge/-Unity-000000?style=flat-square&logo=unity&logoColor=white)
![Figma](https://img.shields.io/badge/-Figma-F24E1E?style=flat-square&logo=figma&logoColor=white)
![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/-Linux-FCC624?style=flat-square&logo=linux&logoColor=black)

**AI & LLM**: Claude API · prompt engineering · on-device ML (TFLite, ONNX)

## 📌 Featured Projects

### 🛡️ Fraud Review Platform
*Cloud Computing module · team of 4 · private repo*

- **Situation:** Card fraud is rare (about 3.5% of payments in the data), so fraud teams cannot check every transaction.
- **Task:** Build a platform that puts the riskiest transactions in front of analysts first and helps them decide quickly.
- **Action:** An XGBoost model trained on real anonymised payment data scores each transaction and fills a fixed review queue with the highest-risk cases. A Claude-powered helper writes a short summary of each case, and analysts record their decisions in the app. The platform runs on AWS with secure sign-in and scales automatically under load.
- **Result:** Of the 886 transactions flagged for review, 777 (87.7%) were real fraud, compared with 24 for a basic approach.

`Python` `XGBoost` `FastAPI` `PostgreSQL` `AWS` `Claude API`

### 📉 Quant Kings: Stock Risk Watchlist
*Big Data module · team project · private repo*

- **Situation:** A risk team covering about 500 large US stocks can only review a few dozen each week.
- **Task:** Produce a weekly watchlist of the stocks most likely to drop sharply, so review time goes where it matters most.
- **Action:** A data pipeline on AWS processes 13 GB of stock prices, global news events and company filings. It cleans the data, builds weekly features and trains a model that ranks every stock by its risk of a sharp fall.
- **Result:** Each week's watchlist caught almost twice as many real drops as random picks. A cost study found a cluster setup that made each run 44% cheaper.

`PySpark` `Hadoop` `Hive` `AWS EMR` `Python`

### 🏠 [RoofLens SG](https://github.com/BlueberryDealer/INF2003-RoofLens-SG)
*Database Systems module · team of 5*

- **Situation:** HDB resale buyers have to weigh price, location, nearby amenities and commute time across thousands of flats.
- **Task:** Help buyers find the buildings that best fit their budget and priorities, and show why each one fits.
- **Action:** A PostgreSQL database holds nearly one million resale records alongside MRT stations, schools, hawker centres and other amenities. MongoDB stores building profiles and resident reviews. Buyers can describe what they want in one sentence, and the AI assistant JevAI fills in the search filters for them.
- **Result:** Buyers get a ranked list of buildings with the reasons behind each score, plus price trends, nearby amenities, flats for sale and viewing bookings.

`PostgreSQL` `MongoDB` `FastAPI` `React` `Docker`

### 🥤 [QUENCH: Drinks E-Commerce Site](https://github.com/BlueberryDealer/INF1005-Project)
*Web Systems module · team of 6*

- **Situation:** A drinks brand needs an online store where customers can browse, buy and get help easily.
- **Task:** Build a complete shopping site with customer accounts and an admin side for managing products and orders.
- **Action:** The site includes a product catalogue, a cart and checkout with discount coupons, an AI chatbot for customer support, a Google Maps store locator and a dark/light theme.
- **Result:** A working, accessible online store hosted on Google Cloud.

`PHP` `MySQL` `JavaScript` `Bootstrap`

### More Projects

- [**Abstract Engine**](https://github.com/DerrickHoZX/OOP-Project): a reusable 2D game engine in Java that handles scenes, movement, collisions and input, so new games can be built without changing the core. *(Java · libGDX)*
- [**Stock Market Trend Analysis**](https://github.com/chloelxy/P4-3): a dashboard for exploring stock prices, moving averages, up and down streaks, and the best days to buy and sell. *(Python · Streamlit · pytest)*
- [**MRT Route Finder**](https://github.com/BlueberryDealer/MRT-Route-Finder): finds the fastest route, fewest stops or fewest transfers between Singapore MRT stations using Dijkstra's algorithm. *(Python · Tkinter)*
- [**Portfolio Website**](https://github.com/BlueberryDealer/portfolio-website): my personal portfolio site. *(Next.js · Tailwind)*

## 📊 GitHub Stats

<p>
  <img src="https://github-readme-stats.vercel.app/api?username=BlueberryDealer&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github" height="160" alt="GitHub stats"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=BlueberryDealer&layout=compact&theme=tokyonight&hide_border=true" height="160" alt="Top languages"/>
</p>

## 📜 Certifications

Fundamentals of Deep Learning (NVIDIA) · Blockchain Basics (Coursera) · NETS QR (Mobile) · Computer Networking (Google)

## 📫 Let's Connect

[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mowli02/)
[![Email](https://img.shields.io/badge/-Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:mowlianandan@gmail.com)
