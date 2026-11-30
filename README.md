# Hey, I'm Mowli 👋

**Applied Computing (FinTech)** undergraduate at **Singapore Institute of Technology**, headed toward the payments and web3 side of fintech.

I enjoy building data and machine learning projects that solve real problems, from spotting card fraud to helping home buyers compare flats.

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

- **Situation:** Fraud is rare (about 3.5% of card payments in our data), so a fraud team cannot check every transaction.
- **Task:** I owned the fraud model, the risk scoring, the AI case helper and the evaluation.
- **Action:** I trained an XGBoost model on real anonymised payment data and ranked transactions from highest to lowest risk, so analysts see the riskiest cases first. I also built a helper using the Claude API that writes a short case summary. The platform shows a summary only if every number in it matches the actual data.
- **Result:** Of the 886 transactions the model flagged, 777 (87.7%) were real fraud. A basic approach caught only 24 with the same number of flags. The team deployed the platform on AWS.

`Python` `XGBoost` `pandas` `Claude API`

### 📉 Quant Kings: Stock Risk Watchlist
*Big Data module · team project · private repo*

- **Situation:** A risk team watching about 500 large US stocks can only review a few dozen each week.
- **Task:** Our team built a data pipeline on AWS that processes 13 GB of stock prices and news to pick the stocks most likely to drop sharply each week.
- **Action:** I combined every stage into one notebook that runs from raw data to final charts. I also wrote the business analysis, ran a study comparing cluster setups to lower cost, and added checks to confirm that every number in our report matches the results.
- **Result:** The full pipeline reruns from scratch on a new cluster and passes every check. The cost study found a setup that cut the cost of each run by 44%. The model's weekly picks held almost twice as many real drops as random picks.

`PySpark` `Hive SQL` `AWS EMR` `Python`

### 🏠 [RoofLens SG](https://github.com/BlueberryDealer/INF2003-RoofLens-SG)
*Database Systems module · team of 5*

- **Situation:** HDB resale buyers have to weigh price, location, nearby amenities and commute time across thousands of flats.
- **Task:** Build a platform that ranks buildings for each buyer and explains why each one scored the way it did.
- **Action:** I designed the PostgreSQL database and built the FastAPI backend and React pages. I added MongoDB for building profiles and resident reviews. I also built JevAI, which lets buyers describe what they want in one sentence and fills in the search filters for them. Finally, I benchmarked how the database performs.
- **Result:** The platform ranks buildings from 988,657 real resale records by budget, priorities and commute to work. It shows the reasons behind each score, along with price trends and nearby amenities.

`PostgreSQL` `MongoDB` `FastAPI` `React` `Docker`

### 🥤 [QUENCH: Drinks E-Commerce Site](https://github.com/BlueberryDealer/INF1005-Project)
*Web Systems module · team of 6*

- **Situation:** Our team built an online drinks store with a shopping cart, coupons, an AI chatbot and a store locator.
- **Task:** I focused on making the site reliable and accessible before submission.
- **Action:** I fixed bugs in the cart, coupon and checkout flows and worked on the AI chatbot. I also fixed the map loading and accessibility (WCAG) issues and moved the API key out of the code into a config file.
- **Result:** We delivered a working store hosted on Google Cloud, with a chatbot, store locator and coupon system that work properly.

`PHP` `MySQL` `JavaScript` `Bootstrap`

### More Projects

- [**Abstract Engine**](https://github.com/DerrickHoZX/OOP-Project): a reusable 2D game engine in Java, built by a team. I built the scene system, made the collision detection reusable, and reorganised the code into clean packages. *(Java · libGDX)*
- [**Stock Market Trend Analysis**](https://github.com/chloelxy/P4-3): a dashboard for exploring stock prices, built by a team. I added the moving-average and daily-return features and the max-profit calculator, and wrote their tests. *(Python · Streamlit · pytest)*
- [**MRT Route Finder**](https://github.com/BlueberryDealer/MRT-Route-Finder): a team project that finds the fastest route, fewest stops or fewest transfers between Singapore MRT stations using Dijkstra's algorithm. *(Python · Tkinter)*
- [**Portfolio Website**](https://github.com/BlueberryDealer/portfolio-website): my personal site. *(Next.js · Tailwind)*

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
