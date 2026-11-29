<img src="https://capsule-render.vercel.app/api?type=venom&color=0:0f2027,50:203a43,100:2c5364&height=260&section=header&text=SAAD%20ZAIDI&fontSize=70&fontColor=2DD4BF&animation=twinkling&fontAlignY=40&desc=I%20build%20AI%20that%20ships.&descAlignY=62&descSize=24&descColor=ffffff" width="100%" alt="Saad Zaidi"/>

<p align="center">
  <a href="https://git.io/typing-svg"><img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=2DD4BF&center=true&vCenter=true&width=760&lines=Teaching+cameras+to+spot+unsafe+behavior;Turning+raw+sensor+data+into+predictions;Building+AI+SaaS+from+database+to+deployment" alt="Typing SVG"/></a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/saad-zaidi-42a253357"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="mailto:saadzaidi129@gmail.com"><img src="https://img.shields.io/badge/Email_me-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <img src="https://komarev.com/ghpvc/?username=SaadZaidi1&style=for-the-badge&color=2c5364&label=VIEWS"/>
</p>

```python
class Saad:
    role      = "AI & Software Engineer"
    based_in  = "Karachi, Pakistan 🇵🇰"
    studying  = "BS Computer Science @ FAST-NUCES (2027)"
    now       = "Computer Vision @ The Disrupt Labs"
    obsessed_with = ["computer vision", "ML in production", "clean backends", "shipping"]
    core_stack = ["PyTorch", "FastAPI", "PostgreSQL", "React", "Docker"]
    open_to   = "AI/ML · backend · full-stack · freelance"
```

---

## 🧠 What I Build

<table>
<tr>
<td width="33%" valign="top">

### 👁️ Computer Vision
Real-time video understanding: detecting phones, smoking, fire, and unsafe posture with **YOLO**, **MediaPipe**, and sequence models.

</td>
<td width="33%" valign="top">

### 📈 ML Pipelines
Anomaly detection, fault prediction, and remaining-useful-life models on messy industrial and telecom data, with explainability built in.

</td>
<td width="33%" valign="top">

### ⚙️ AI Products
Full-stack SaaS with LLM automation, auth, payments, background jobs, and deployment, owned end to end.

</td>
</tr>
</table>

---

## 🚀 Featured Projects

### 👁️ Workplace Safety: Human Activity Recognition
*Flags unsafe or non-compliant worker behavior from live and recorded video. Built at The Disrupt Labs.*

A **dedicated model per behavior** instead of one overloaded detector:

```mermaid
flowchart LR
    V[📹 Live / recorded video] --> F[OpenCV frames]
    F --> Y[YOLO<br/>phone · smoke · fire]
    F --> M[MediaPipe pose<br/>body state]
    F --> L[LSTM over frames<br/>entrance guard check]
    Y --> I[🚨 Flagged incidents]
    M --> I
    L --> I
    I --> D[Review dashboard]
```

`PyTorch` `YOLO` `MediaPipe` `OpenCV` `LSTM` `Flask` `PostgreSQL`

---

### ⚓ Anchor AI: ADHD Accountability Agent
*A SaaS agent that manages your tasks over WhatsApp: check-ins, reminders, and tiny next steps.*

- 🧩 GPT-4o Mini pipeline for **intent classification, task extraction, and micro-step generation**
- ⏰ Celery Beat sends timezone-aware morning check-ins, reminders, and end-of-day summaries
- 💳 Paddle subscriptions with **HMAC-SHA256 verified, idempotent webhooks**
- 🗄️ 18-table PostgreSQL schema (async SQLAlchemy, Alembic, JSONB prefs, partial indexes)

```mermaid
flowchart LR
    U[💬 WhatsApp user] --> API[FastAPI]
    API --> LLM[GPT-4o Mini<br/>intent + tasks]
    API --> DB[(PostgreSQL)]
    CB[Celery Beat] --> R[(Redis)] --> W[Workers] --> U
    P[Paddle] -- signed webhook --> API
    D[React dashboard] --> API
```

`FastAPI` `React` `PostgreSQL` `OpenAI` `Celery` `Redis` `Paddle` `Docker` `Render` `Vercel`

---

### 🏭 CNC Process Monitoring & Defect Prediction
*Predicts anomalies, tool wear, and remaining useful life from 18 GB of machine sensor data.*

<table>
<tr>
<td align="center"><b>0.93</b><br/>F1 anomaly detection<br/><sub>LSTM Autoencoder (+43%)</sub></td>
<td align="center"><b>88%</b><br/>tool-wear accuracy<br/><sub>1D-CNN + XGBoost</sub></td>
<td align="center"><b>1,000+</b><br/>engineered features<br/><sub>FFT · statistical · mechanical</sub></td>
<td align="center"><b>SHAP</b><br/>full explainability<br/><sub>BiLSTM + Attention for RUL</sub></td>
</tr>
</table>

`PyTorch` `XGBoost` `scikit-learn` `SHAP`

---

### 👕 3DShopX: AI 3D T-Shirt Customizer
*Design a shirt in real time: colors, textures, decals, multi-angle view, and AI-generated artwork applied straight onto the 3D model (Stability AI).*

`React` `Three.js` `React-Three-Fiber` `Valtio` `Node.js` `Express`

---

## 🧰 Tech Stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,cpp,js,ts,pytorch,tensorflow,sklearn,opencv,huggingface,fastapi,flask,django,nodejs,react,threejs,postgres,mysql,redis,supabase,docker,kubernetes,githubactions,linux,git,vercel&perline=9" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/YOLO-00FFFF?style=flat-square&logoColor=black"/>
  <img src="https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=google&logoColor=white"/>
  <img src="https://img.shields.io/badge/XGBoost-337AB7?style=flat-square"/>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/>
  <img src="https://img.shields.io/badge/RAG-0f766e?style=flat-square"/>
  <img src="https://img.shields.io/badge/OpenAI_API-412991?style=flat-square&logo=openai&logoColor=white"/>
  <img src="https://img.shields.io/badge/Celery-37814A?style=flat-square&logo=celery&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=flat-square"/>
</p>

## ✅ Quality & Tooling

**Testing:**
<img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white"/>
<img src="https://img.shields.io/badge/Chromium-4285F4?style=flat-square&logo=googlechrome&logoColor=white"/>
<img src="https://img.shields.io/badge/Automated_Testing-0f766e?style=flat-square"/>
<img src="https://img.shields.io/badge/Manual_Testing-0f766e?style=flat-square"/>
<img src="https://img.shields.io/badge/API_Testing-0f766e?style=flat-square"/>

**Dev tools:**
<img src="https://img.shields.io/badge/Claude_Code-D97757?style=flat-square&logo=anthropic&logoColor=white"/>
<img src="https://img.shields.io/badge/Codex-412991?style=flat-square&logo=openai&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenCode-111827?style=flat-square"/>
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white"/>

---

## 📊 Activity

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=SaadZaidi1&show_icons=true&theme=tokyonight&hide_border=true&count_private=true"/>
  <img height="165" src="https://github-readme-streak-stats.herokuapp.com/?user=SaadZaidi1&theme=tokyonight&hide_border=true"/>
</p>
<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=SaadZaidi1&theme=tokyo-night&hide_border=true&area=true" width="100%"/>
</p>

---

<p align="center">
  <b>Got a vision, ML, or backend problem worth solving? Let's talk.</b><br/><br/>
  <a href="mailto:saadzaidi129@gmail.com"><img src="https://img.shields.io/badge/saadzaidi129@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <a href="https://www.linkedin.com/in/saad-zaidi-42a253357"><img src="https://img.shields.io/badge/Saad_Zaidi-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
</p>

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,100:0f2027&height=100&section=footer" width="100%" alt="footer"/>
