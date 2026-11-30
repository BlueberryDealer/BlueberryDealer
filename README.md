<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Mowli&fontSize=70&fontColor=ffffff&fontAlignY=38&desc=Applied%20Computing%20(FinTech)%20%C2%B7%20Singapore%20Institute%20of%20Technology&descSize=16&descAlignY=60&animation=fadeIn" alt="Mowli" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/BlueberryDealer">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&duration=3000&pause=800&color=4FC3F7&center=true&vCenter=true&width=560&lines=Building+AI+agents+%F0%9F%A4%96;Exploring+payments+and+web3+%F0%9F%92%B3;Turning+complex+data+into+clear+decisions+%F0%9F%93%8A" alt="Typing intro"/>
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mowli02/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:mowlianandan@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <img src="https://komarev.com/ghpvc/?username=BlueberryDealer&style=for-the-badge&color=2c5364&label=PROFILE+VIEWS" alt="Profile views"/>
</p>

---

## 👋 About Me

**Applied Computing (FinTech)** undergraduate at **Singapore Institute of Technology**, with a strong interest in **AI agents**, **payments** and **web3**.

I build full-stack applications and data-driven projects that turn complex data into clear decisions, from flagging fraudulent payments to helping home buyers compare flats.

```yaml
focus:      [AI Agents, Payments, Web3]
building:   Full-stack apps · Data pipelines · ML models
based_in:   Singapore 🇸🇬
```

---

## 🛠️ Tech Stack

<table>
  <tr>
    <td align="center" width="180"><b>Languages</b></td>
    <td><img src="https://skillicons.dev/icons?i=py,java,js,ts,dart,php,c,html,css&perline=9" alt="Languages"/></td>
  </tr>
  <tr>
    <td align="center"><b>Backend & Data</b></td>
    <td><img src="https://skillicons.dev/icons?i=fastapi,postgres,mongodb,mysql,tensorflow&perline=9" alt="Backend and data"/></td>
  </tr>
  <tr>
    <td align="center"><b>Cloud & DevOps</b></td>
    <td><img src="https://skillicons.dev/icons?i=aws,gcp,docker,linux,git&perline=9" alt="Cloud and DevOps"/></td>
  </tr>
  <tr>
    <td align="center"><b>Frontend & Mobile</b></td>
    <td><img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,bootstrap,flutter,unity,figma&perline=9" alt="Frontend and mobile"/></td>
  </tr>
  <tr>
    <td align="center"><b>ML & Big Data</b></td>
    <td>
      <img src="https://img.shields.io/badge/XGBoost-189FDD?style=for-the-badge" alt="XGBoost"/>
      <img src="https://img.shields.io/badge/PySpark-E25A1C?style=for-the-badge&logo=apachespark&logoColor=white" alt="PySpark"/>
      <img src="https://img.shields.io/badge/Hive-FDEE21?style=for-the-badge&logo=apachehive&logoColor=black" alt="Hive"/>
      <img src="https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="pandas"/>
      <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Streamlit"/>
    </td>
  </tr>
  <tr>
    <td align="center"><b>AI & LLM</b></td>
    <td>
      <img src="https://img.shields.io/badge/Claude_API-D97757?style=for-the-badge&logo=anthropic&logoColor=white" alt="Claude API"/>
      <img src="https://img.shields.io/badge/Prompt_Engineering-6E40C9?style=for-the-badge" alt="Prompt engineering"/>
      <img src="https://img.shields.io/badge/TFLite_%2F_ONNX-FF6F00?style=for-the-badge&logo=onnx&logoColor=white" alt="TFLite and ONNX"/>
    </td>
  </tr>
</table>

---

## 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

### 🛡️ Fraud Review Platform
<sub>Cloud Computing · Team of 4 · 🔒 Private</sub>

Ranks card payments by fraud risk so analysts review the most dangerous cases first.

**🎯 87.7%** of flagged cases were real fraud

<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/> <img src="https://img.shields.io/badge/XGBoost-189FDD?style=flat-square"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/> <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/> <img src="https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white"/> <img src="https://img.shields.io/badge/Claude_API-D97757?style=flat-square&logo=anthropic&logoColor=white"/>

<details>
<summary><b>View STAR breakdown</b></summary>
<br/>

- **Situation:** Card fraud is rare (about 3.5% of payments in the data), so fraud teams cannot check every transaction.
- **Task:** Build a platform that puts the riskiest transactions in front of analysts first and helps them decide quickly.
- **Action:** An XGBoost model trained on real anonymised payment data scores each transaction and fills a fixed review queue with the highest-risk cases. A Claude-powered helper writes a short summary of each case, and analysts record their decisions in the app. The platform runs on AWS with secure sign-in and scales automatically under load.
- **Result:** Of the 886 transactions flagged for review, 777 (87.7%) were real fraud, compared with 24 for a basic approach.

</details>

</td>
<td width="50%" valign="top">

### 📉 Quant Kings: Stock Risk Watchlist
<sub>Big Data · Team Project · 🔒 Private</sub>

A weekly watchlist of the S&P 500 stocks most likely to drop sharply, built on a big data pipeline.

**📦 13 GB** of prices, news and filings · **💰 44%** cheaper per run

<img src="https://img.shields.io/badge/PySpark-E25A1C?style=flat-square&logo=apachespark&logoColor=white"/> <img src="https://img.shields.io/badge/Hadoop-66CCFF?style=flat-square&logo=apachehadoop&logoColor=black"/> <img src="https://img.shields.io/badge/Hive-FDEE21?style=flat-square&logo=apachehive&logoColor=black"/> <img src="https://img.shields.io/badge/AWS_EMR-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white"/> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>

<details>
<summary><b>View STAR breakdown</b></summary>
<br/>

- **Situation:** A risk team covering about 500 large US stocks can only review a few dozen each week.
- **Task:** Produce a weekly watchlist of the stocks most likely to drop sharply, so review time goes where it matters most.
- **Action:** A data pipeline on AWS processes 13 GB of stock prices, global news events and company filings. It cleans the data, builds weekly features and trains a model that ranks every stock by its risk of a sharp fall.
- **Result:** Each week's watchlist caught almost twice as many real drops as random picks. A cost study found a cluster setup that made each run 44% cheaper.

</details>

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏠 [RoofLens SG](https://github.com/BlueberryDealer/INF2003-RoofLens-SG)
<sub>Database Systems · Team of 5</sub>

Helps HDB resale buyers find the buildings that best fit their budget, priorities and commute.

**🏘️ 988K** resale records · **🤖 JevAI** one-sentence search

<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/> <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white"/> <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/> <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>

<details>
<summary><b>View STAR breakdown</b></summary>
<br/>

- **Situation:** HDB resale buyers have to weigh price, location, nearby amenities and commute time across thousands of flats.
- **Task:** Help buyers find the buildings that best fit their budget and priorities, and show why each one fits.
- **Action:** A PostgreSQL database holds nearly one million resale records alongside MRT stations, schools, hawker centres and other amenities. MongoDB stores building profiles and resident reviews. Buyers can describe what they want in one sentence, and the AI assistant JevAI fills in the search filters for them.
- **Result:** Buyers get a ranked list of buildings with the reasons behind each score, plus price trends, nearby amenities, flats for sale and viewing bookings.

</details>

</td>
<td width="50%" valign="top">

### 🥤 [QUENCH: Drinks E-Commerce](https://github.com/BlueberryDealer/INF1005-Project)
<sub>Web Systems · Team of 6</sub>

A complete online drinks store with an AI chatbot, store locator and discount coupons.

**☁️ Hosted** on Google Cloud · **♿ WCAG** accessible

<img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white"/> <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/> <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/> <img src="https://img.shields.io/badge/Bootstrap-7952B3?style=flat-square&logo=bootstrap&logoColor=white"/>

<details>
<summary><b>View STAR breakdown</b></summary>
<br/>

- **Situation:** A drinks brand needs an online store where customers can browse, buy and get help easily.
- **Task:** Build a complete shopping site with customer accounts and an admin side for managing products and orders.
- **Action:** The site includes a product catalogue, a cart and checkout with discount coupons, an AI chatbot for customer support, a Google Maps store locator and a dark/light theme.
- **Result:** A working, accessible online store hosted on Google Cloud.

</details>

</td>
</tr>
</table>

<details>
<summary><b>🧩 More projects</b></summary>
<br/>

| Project | What it does | Tech |
|---|---|---|
| [**Abstract Engine**](https://github.com/DerrickHoZX/OOP-Project) | A reusable 2D game engine that handles scenes, movement, collisions and input, so new games can be built without changing the core | Java · libGDX |
| [**Stock Market Trend Analysis**](https://github.com/chloelxy/P4-3) | A dashboard for exploring stock prices, moving averages, up and down streaks, and the best days to buy and sell | Python · Streamlit · pytest |
| [**MRT Route Finder**](https://github.com/BlueberryDealer/MRT-Route-Finder) | Finds the fastest route, fewest stops or fewest transfers between Singapore MRT stations using Dijkstra's algorithm | Python · Tkinter |
| [**Portfolio Website**](https://github.com/BlueberryDealer/portfolio-website) | My personal portfolio site | Next.js · Tailwind |

</details>

---

## 📊 GitHub Stats

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=BlueberryDealer&show_icons=true&theme=tokyonight&hide_border=true&rank_icon=github&include_all_commits=true" height="165" alt="GitHub stats"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=BlueberryDealer&layout=compact&theme=tokyonight&hide_border=true&langs_count=8" height="165" alt="Top languages"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=BlueberryDealer&theme=tokyonight&hide_border=true" alt="GitHub streak"/>
</p>

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=BlueberryDealer&theme=tokyo-night&hide_border=true&area=true" width="100%" alt="Contribution graph"/>
</p>

---

## 📜 Certifications

<p>
  <img src="https://img.shields.io/badge/NVIDIA-Fundamentals_of_Deep_Learning-76B900?style=for-the-badge&logo=nvidia&logoColor=white" alt="NVIDIA Fundamentals of Deep Learning"/>
  <img src="https://img.shields.io/badge/Coursera-Blockchain_Basics-0056D2?style=for-the-badge&logo=coursera&logoColor=white" alt="Coursera Blockchain Basics"/>
  <img src="https://img.shields.io/badge/NETS-QR_(Mobile)-E60012?style=for-the-badge" alt="NETS QR Mobile"/>
  <img src="https://img.shields.io/badge/Google-Computer_Networking-4285F4?style=for-the-badge&logo=google&logoColor=white" alt="Google Computer Networking"/>
</p>

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" alt="Footer" width="100%"/>
</p>
