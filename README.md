<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=200&section=header&text=Sairaj%20Bhise&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Edge%20AI%20%C2%B7%20Machine%20Learning%20%C2%B7%20Cloud&descAlignY=58&descSize=20" alt="Sairaj Bhise banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/SairajBhise2005">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=800&color=36BCF7&center=true&vCenter=true&width=700&lines=Distilling+421M+%E2%86%92+11M+params+onto+a+Jetson+Nano;Edge+AI+for+social+good;Robots+that+decide+in+6.2+ms;NLP+that+reads+the+fine+print;PostgreSQL+on+AWS%2C+tuned+and+monitored" alt="Typing SVG"/>
  </a>
</p>

<p align="center">
  <a href="mailto:sairajbhise2005@gmail.com"><img src="https://img.shields.io/badge/Email-sairajbhise2005%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://www.linkedin.com/in/sairaj-bhise/"><img src="https://img.shields.io/badge/LinkedIn-sairaj--bhise-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <img src="https://komarev.com/ghpvc/?username=SairajBhise2005&style=for-the-badge&color=2c5364&label=PROFILE+VIEWS" alt="Profile views"/>
</p>

---

## 👋 About me

I put machine learning on **small devices that have to make real decisions**: robots, health sensors, and library tools. I care about **AI for social good**, and I like models that are fast, measurable, and safe.

- 🎓 **B.Tech Computer Science** at Vidyashilp University, Bengaluru. Major: Data Science (Hons). Minor: Finance.
- 🛠️ **Database Administration & Infrastructure Intern** at **JUSdb**. I run PostgreSQL and MySQL on AWS EC2 and handle replication, backups, WAL, and query tuning.
- 📚 **Village Library Fellow** at **Sangiti Foundation**. I built an LLM-powered app that catalogues books from their barcodes.
- 🌍 **Google Student Ambassador**. Fundraiser for **Muskurahat Foundation** (raised ₹15,000+ in one month).
- 🔭 Current focus: **knowledge distillation, edge AI on Jetson, and NLP for legal text**.
- 📍 Pune / Bengaluru, India

---

## 🚀 Featured projects

<table>
<tr>
<td width="50%" valign="top">

### 🤖 ARJUNA: Distilling Laya into an Edge Robot
A fine-tuned 421M-parameter model distilled into an **11M-parameter BERT-mini** that runs on a **Jetson Nano**. It lets a wheeled robot follow one person using camera and LiDAR input.

- ⚡ **6.2 ms** per decision, with **98.65%** skill accuracy
- 🛡️ **0 unsafe decisions** in 152 danger scenes
- 🧯 The safety layer stopped the robot at **0.34 m** when the model was deliberately wrong

![TensorRT](https://img.shields.io/badge/TensorRT-76B900?style=flat-square&logo=nvidia&logoColor=white)
![ROS](https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white)
![Jetson](https://img.shields.io/badge/Jetson_Nano-76B900?style=flat-square&logo=nvidia&logoColor=white)
![Docker](https://img.shields.io/badge/Gazebo_%2B_Docker-2496ED?style=flat-square&logo=docker&logoColor=white)

[**Simulator →**](https://github.com/SairajBhise2005/Arjuna-SIMULATOR) · [**Camera workspace →**](https://github.com/SairajBhise2005/Arjuna-Demo-WS)

</td>
<td width="50%" valign="top">

### 😴 Multi-Modal AIoT Elderly Sleep Monitor
An edge system that combines **pulse-oximeter** readings with an **OAK-D camera** to watch over elderly people while they sleep, without anything they have to wear or attach.

- 👁️ MobileNetV2 eye-state classifier: **98.38%** test accuracy
- 💓 LSTM that spots unusual heart-rate and SpO2 readings: **97.87%** accuracy
- 📡 ESP32 + Jetson Nano, sending data over MQTT, with models exported to ONNX

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=google&logoColor=white)

[**Full pipeline →**](https://github.com/SairajBhise2005/Sleep-Pattern-Detection-using-Deep-Learning) · [**Vision experiments →**](https://github.com/SairajBhise2005/MobileNetV2)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ⚖️ ContractSentry 🔒 *(in progress)*
An NLP system that reads employment contracts and flags **which clauses put the employee or the employer at risk**. Each flag comes with a confidence score and the paragraph it is based on.

- 📄 OCR → retrieval pipeline, followed by an 18-question decision layer
- 📈 TF-IDF + logistic regression: **0.875 AUROC** on 30 contracts the model had not seen

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-8A2BE2?style=flat-square)

*The repository is private while the work is in progress.*

</td>
<td width="50%" valign="top">

### 📊 DBWatch: PostgreSQL Monitoring Dashboard
A self-hosted DBA dashboard, inspired by pgAdmin and Grafana, that monitors PostgreSQL running on **AWS EC2 and RDS**.

- 🔎 Live monitoring pages and suggestions for cutting cloud costs
- 🧠 An **Isolation Forest** model that spots unusual patterns across several CloudWatch metrics at once, and falls back to a simpler check if the model fails

![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)

[**View repo →**](https://github.com/SairajBhise2005/dbwatch)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📚 Book Cataloguing for Village Libraries
A browser tool that catalogues books into a Google Sheet. It scans the **ISBN** with the phone camera. If the ISBN lookup fails, it uses **Gemini Vision** to read the cover photo instead. No app to install.

- 🏘️ Built to make libraries easier to use for rural communities

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Gemini](https://img.shields.io/badge/Gemini_Vision-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)

[**View repo →**](https://github.com/SairajBhise2005/Book-Cataloguing)

</td>
<td width="50%" valign="top">

### 🎨 ArtisanAI: GenAI Social Media for Artisans
A hackathon project. Artisans describe their products **by speaking in their own language**, and ArtisanAI turns that into ready-to-post social media content.

- 🗣️ Speech to text, then GenAI content generation and scheduling

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![GenAI](https://img.shields.io/badge/GenAI-FF4F8B?style=flat-square)

[**View repo →**](https://github.com/SairajBhise2005/GenAI-Hackathon-Artgram)

</td>
</tr>
</table>

<details>
<summary><b>📂 More projects</b></summary>
<br/>

| Project | What it is | Stack |
|---|---|---|
| [ACE-HIRE](https://github.com/SairajBhise2005/ACE-HIRE_AI-Powered-Interviewer) | AI interview practice: resume–job matching, tailored questions, feedback | Python, GenAI |
| [RPS-MLOps](https://github.com/SairajBhise2005/RPS-MLOPs) | ML inference pipeline served with FastAPI, using a Rock-Paper-Scissors game | FastAPI |
| [SmartBilling-DBMS](https://github.com/SairajBhise2005/SmartBilling-DBMS) | Billing, invoicing and payment-tracking web app | Python, Streamlit, Supabase |
| [PGHive](https://github.com/SairajBhise2005/PGHive) | Console app for managing paying-guest rentals, built to show OOP design | Java |
| [UniVAL](https://github.com/SairajBhise2005/UniVAL) | Faculty evaluation scheduling and student feedback system | Java, JavaFX, Maven |
| [Pet-Adoption-System](https://github.com/SairajBhise2005/Pet-Adoption-System) | Pet adoption system with custom exceptions, built to show OOP design | Java |
| [Exploratory Data Analysis](https://github.com/SairajBhise2005/Exploratory_Data_Analysis-) | Collection of EDA notebooks | Jupyter, pandas |
| [Cypress_Tests](https://github.com/SairajBhise2005/Cypress_Tests) | End-to-end login tests using page objects, fixtures, and custom commands | Cypress, JS |
| [ascii_project](https://github.com/SairajBhise2005/ascii_project) | Turns a live webcam feed into ASCII art in real time | Python, OpenCV |

</details>

---

## 🧰 Tech stack

**Languages**<br/>
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=for-the-badge&logo=c&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

**AI / ML**<br/>
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=for-the-badge&logo=onnx&logoColor=white)
![TensorRT](https://img.shields.io/badge/TensorRT-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![YOLO](https://img.shields.io/badge/YOLOv8-111F68?style=for-the-badge&logo=ultralytics&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=for-the-badge&logo=google&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

**Edge AI & IoT**<br/>
![Jetson](https://img.shields.io/badge/NVIDIA_Jetson-76B900?style=for-the-badge&logo=nvidia&logoColor=white)
![ROS](https://img.shields.io/badge/ROS_2-22314E?style=for-the-badge&logo=ros&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00878F?style=for-the-badge&logo=arduino&logoColor=white)
![LiDAR](https://img.shields.io/badge/LiDAR-333333?style=for-the-badge)
![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white)

**Cloud & databases**<br/>
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)

**Tools**<br/>
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)

---

## 📈 GitHub stats

<p align="center">
  <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/profile-details?username=SairajBhise2005&theme=tokyonight" alt="Profile details"/>
</p>

<p align="center">
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=SairajBhise2005&theme=tokyonight" alt="GitHub stats"/>
  <img width="49%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=SairajBhise2005&theme=tokyonight" alt="Repos per language"/>
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=SairajBhise2005&theme=tokyonight&hide_border=true" alt="GitHub streak"/>
</p>

## 🐍 Contribution snake

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SairajBhise2005/SairajBhise2005/output/github-snake-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/SairajBhise2005/SairajBhise2005/output/github-snake.svg"/>
    <img alt="Contribution snake" src="https://raw.githubusercontent.com/SairajBhise2005/SairajBhise2005/output/github-snake.svg"/>
  </picture>
</p>

---

## 🤝 Let's connect

I'm open to **internships and research roles in ML, edge AI, NLP, and cloud/data engineering**, especially on social-impact projects.

<p align="center">
  <a href="mailto:sairajbhise2005@gmail.com"><img src="https://img.shields.io/badge/Say_hi-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://www.linkedin.com/in/sairaj-bhise/"><img src="https://img.shields.io/badge/Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" alt="footer" width="100%"/>
</p>
