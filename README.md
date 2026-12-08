<!-- Header -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=150&section=header&text=Sairaj%20Bhise&fontSize=60&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Edge%20AI%20%C2%B7%20Machine%20Learning%20%C2%B7%20Cloud&descAlignY=62&descSize=20" alt="Sairaj Bhise banner" width="100%"/>
</p>

<p align="center">
  <a href="https://github.com/SairajBhise2005/Arjuna-SIMULATOR">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SairajBhise2005/SairajBhise2005/main/assets/arjuna-telemetry-dark.svg"/>
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/SairajBhise2005/SairajBhise2005/main/assets/arjuna-telemetry-light.svg"/>
      <img alt="ARJUNA on a Jetson Nano: 421M to 11M parameters, 6.2 ms per decision, 98.65% skill accuracy, 0 unsafe decisions in 152 danger scenes, safety stop at 0.34 m" src="https://raw.githubusercontent.com/SairajBhise2005/SairajBhise2005/main/assets/arjuna-telemetry-dark.svg" width="900"/>
    </picture>
  </a>
</p>

<p align="center">
  <a href="mailto:sairajbhise2005@gmail.com"><img src="https://img.shields.io/badge/Email-sairajbhise2005%40gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://www.linkedin.com/in/sairaj-bhise/"><img src="https://img.shields.io/badge/LinkedIn-sairaj--bhise-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <img src="https://komarev.com/ghpvc/?username=SairajBhise2005&style=for-the-badge&color=2c5364&label=PROFILE+VIEWS" alt="Profile views"/>
</p>

<p align="center"><a href="#-featured-projects">Projects</a> · <a href="#-tech-stack">Stack</a> · <a href="mailto:sairajbhise2005@gmail.com">Contact</a></p>

<p align="center">Open to <b>Edge AI / ML internships and research roles</b>.</p>

---

## 👋 Hi, I'm Sairaj

I build ML that runs **on the device**: robots, health sensors and library tools that have to decide in milliseconds. I care most about **AI for social good**, and I like models that are fast, measurable and safe.

| | |
|---|---|
| 🎯 **Focus** | Knowledge distillation · Edge AI on Jetson · NLP for legal text |
| 🛠️ **Now** | DBA & Infrastructure Intern at **JUSdb**: PostgreSQL/MySQL on AWS EC2, replication, query tuning |
| 🎓 **Study** | B.Tech CS (Data Science Hons, Finance minor), Vidyashilp University, Bengaluru · CGPA 7.8/10 |
| 🌍 **Service** | Village Library Fellow at Sangiti Foundation · Google Student Ambassador · raised ₹15,000+ for Muskurahat Foundation in one month (Jul–Aug 2024) |

## 🚀 Featured projects

<table>
<tr>
<td width="50%" valign="top">

### 🤖 ARJUNA: Distilling Laya into an Edge Robot
Distilled a 421M-parameter model to an **11M BERT-mini** that runs on a **Jetson Nano** (TensorRT, ROS 2). The robot follows one person using camera and LiDAR.

| latency | skill accuracy | danger scenes |
|---|---|---|
| **6.2 ms** | **98.65%** | **0 unsafe / 152** |

Safety layer stopped the robot at **0.34 m** when the model was deliberately wrong.

![TensorRT](https://img.shields.io/badge/TensorRT-76B900?style=flat-square&logo=nvidia&logoColor=white)
![ROS](https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white)
![Jetson](https://img.shields.io/badge/Jetson_Nano-76B900?style=flat-square&logo=nvidia&logoColor=white)

[**Simulator →**](https://github.com/SairajBhise2005/Arjuna-SIMULATOR) · [**Camera workspace →**](https://github.com/SairajBhise2005/Arjuna-Demo-WS)

</td>
<td width="50%" valign="top">

### 😴 Multi-Modal AIoT Elderly Sleep Monitor
An edge system that combines **pulse-oximeter** readings with an **OAK-D camera** to watch over elderly people while they sleep, with nothing to wear or attach.

- 👁️ MobileNetV2 eye-state classifier: **98.38%** test accuracy
- 💓 LSTM for unusual heart-rate and SpO2 readings: **97.87%** accuracy
- 📡 ESP32 + Jetson Nano over MQTT, models exported to ONNX

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white)

[**Full pipeline →**](https://github.com/SairajBhise2005/Sleep-Pattern-Detection-using-Deep-Learning) · [**Vision experiments →**](https://github.com/SairajBhise2005/MobileNetV2)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📊 DBWatch: PostgreSQL Monitoring Dashboard
A self-hosted DBA dashboard, inspired by pgAdmin and Grafana, that monitors PostgreSQL on **AWS EC2 and RDS**.

- 🔎 Live monitoring pages and cloud-cost suggestions
- 🧠 **Isolation Forest** anomaly detection across several CloudWatch metrics, with a simpler fallback check

![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)

[**View repo →**](https://github.com/SairajBhise2005/dbwatch)

</td>
<td width="50%" valign="top">

### ⚖️ ContractSentry *(in progress)*
An NLP system that reads employment contracts and flags **which clauses put the employee or the employer at risk**, each with a confidence score and the paragraph it is based on.

- 📄 OCR → retrieval pipeline, then an 18-question decision layer
- 📈 TF-IDF + logistic regression: **0.875 AUROC** on 30 unseen contracts

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-8A2BE2?style=flat-square)

*The repository is private while the work is in progress.*

</td>
</tr>
</table>

<details>
<summary><b>📂 More projects</b></summary>
<br/>

| Project | What it is | Stack |
|---|---|---|
| [Book Cataloguing](https://github.com/SairajBhise2005/Book-Cataloguing) | Browser tool for village libraries: scans the ISBN with the phone camera and falls back to **Gemini Vision** on the cover photo. Catalogues into a Google Sheet, no app to install | JavaScript, Gemini Vision |
| [ArtisanAI](https://github.com/SairajBhise2005/GenAI-Hackathon-Artgram) | Hackathon project: artisans describe products **by speaking in their own language** and get ready-to-post social media content | TypeScript, GenAI |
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

## 🧰 Tech stack

| | |
|---|---|
| **Edge AI** | ![Jetson](https://img.shields.io/badge/NVIDIA_Jetson-76B900?style=flat-square&logo=nvidia&logoColor=white) ![TensorRT](https://img.shields.io/badge/TensorRT-76B900?style=flat-square&logo=nvidia&logoColor=white) ![ROS](https://img.shields.io/badge/ROS_2-22314E?style=flat-square&logo=ros&logoColor=white) ![ONNX](https://img.shields.io/badge/ONNX-005CED?style=flat-square&logo=onnx&logoColor=white) ![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white) ![MQTT](https://img.shields.io/badge/MQTT-660066?style=flat-square&logo=mqtt&logoColor=white) |
| **ML** | ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white) ![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white) ![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white) |
| **Cloud & data** | ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) |
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white) |

<details>
<summary><b>📈 GitHub activity</b></summary>
<br/>

<table>
<tr>
<td width="50%" align="center">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=SairajBhise2005&theme=tokyonight"/>
      <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=SairajBhise2005&theme=default"/>
      <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/stats?username=SairajBhise2005&theme=tokyonight" alt="GitHub stats"/>
    </picture>
</td>
<td width="50%" align="center">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=SairajBhise2005&theme=tokyonight"/>
      <source media="(prefers-color-scheme: light)" srcset="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=SairajBhise2005&theme=default"/>
      <img width="100%" src="https://github-profile-summary-cards.vercel.app/api/cards/repos-per-language?username=SairajBhise2005&theme=tokyonight" alt="Repos per language"/>
    </picture>
</td>
</tr>
</table>

</details>

<details>
<summary><b>🐍 Contribution snake</b></summary>
<br/>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SairajBhise2005/SairajBhise2005/output/github-snake-dark.svg"/>
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/SairajBhise2005/SairajBhise2005/output/github-snake.svg"/>
    <img alt="Contribution snake" src="https://raw.githubusercontent.com/SairajBhise2005/SairajBhise2005/output/github-snake.svg"/>
  </picture>
</p>

</details>

---

## 🤝 Let's connect

Open to **Edge AI / ML internships and research roles**, especially on social-impact projects. Email is the fastest way to reach me.

<p align="center">
  <a href="mailto:sairajbhise2005@gmail.com"><img src="https://img.shields.io/badge/Say_hi-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://www.linkedin.com/in/sairaj-bhise/"><img src="https://img.shields.io/badge/Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
</p>

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" alt="footer" width="100%"/>
</p>
