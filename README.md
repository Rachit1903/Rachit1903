<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=170&section=header&text=Rachit%20Chawda&fontSize=46&fontColor=ffffff&fontAlignY=38&desc=AI%20%2F%20ML%20Engineer%20%E2%80%A2%20Full-Stack%20Developer&descAlignY=60&descSize=17" width="100%" alt="Rachit Chawda"/>

<a href="https://github.com/Rachit1903">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=19&duration=3000&pause=900&color=3FA7D6&center=true&vCenter=true&width=620&lines=Building+agentic+RAG+systems+with+LangGraph;Computer+vision+with+PyTorch+%26+Vision+Transformers;Shipping+full-stack+apps+with+Next.js+%26+FastAPI" alt="Typing intro"/>
</a>

<p>
  <a href="https://www.linkedin.com/in/rachit-chawda/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:rachitchawda05@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/></a>
  <a href="https://drive.google.com/file/d/1_p6XB3JbYo20hM68_XX1gljU77qgyj1f/view?usp=drive_link"><img src="https://img.shields.io/badge/Resume-2E7D32?style=for-the-badge&logo=googledrive&logoColor=white" alt="Resume"/></a>
</p>

</div>

## 👋 About me

**What I work on:** RAG & LLM agents · LLM evaluation · Computer vision · Model deployment · Real-time web systems

- 🎓 B.Tech in Information Technology at **Dwarkadas J. Sanghvi College of Engineering**, Mumbai (2023 – 2027) · CGPA **8.4**
- 🤖 I build **LLM and computer-vision systems** and the backends that serve them, and I care about evaluation as much as the model
- 🧑‍🤝‍🧑 **Vice Chairperson, AI & Machine Learning Club** at DJSCE: organizing workshops and building the AI/ML community on campus
- 🌱 Currently going deeper into **agent evaluation, retrieval quality and model deployment**
- 💼 Open to **ML / software engineering internships and new-grad roles**

## 🚀 Featured projects

<table>
<tr>
<td width="50%" valign="top">

### 📑 [FinDocGPT](https://github.com/Rachit1903/FinDocGPT)
**Agentic RAG over SEC 10-K filings**

LangGraph agent that plans, retrieves, computes and verifies answers to analyst questions across the 10-K filings of 10 large-cap tech companies.

- Hybrid search (BM25 + dense) with RRF, cross-encoder reranking and corrective query rewriting
- Grounded calculator tool and claim-level hallucination checks
- On a 45-question gold set: **0.97 faithfulness**, **100% numeric accuracy**, **100% routing accuracy**, answer correctness **0.17 → 0.55** vs. baseline

`Python` `LangGraph` `OpenAI` `Qdrant` `Sentence Transformers` `FastAPI` `React` `Docker`

</td>
<td width="50%" valign="top">

### 🧠 [NeuroScan: Brain Tumor MRI Classification](https://github.com/Rachit1903/swin-brain-tumor-classification)
**Vision Transformer with explainability**

Fine-tuned an ImageNet-pretrained Swin Transformer to classify MRI scans into glioma, meningioma, pituitary tumor and no tumor.

- Two-stage transfer learning: train the head, then fine-tune the last two Swin stages
- **99.24% accuracy** on 1,311 held-out test images, F1 ≥ 0.98 for every class
- **Grad-CAM** heatmaps showing which regions drove each prediction

`PyTorch` `timm` `Swin Transformer` `OpenCV` `Grad-CAM`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ⚔️ [AlgoZenith](https://github.com/Rachit1903/Dev_hacks) · [Live demo](https://dev-hacks-ruddy.vercel.app)
**Real-time 1v1 competitive programming platform** (team project)

- WebSocket matchmaking engine with **sub-100 ms** synchronization across concurrent duel rooms
- Multi-language code execution through the Judge0 API with a non-blocking submission queue
- End-to-end type-safe backend with TypeScript and Prisma ORM, plus an admin dashboard

`Next.js` `TypeScript` `Node.js` `Socket.IO` `Redis` `BullMQ` `PostgreSQL` `Prisma`

</td>
<td width="50%" valign="top">

### 🔭 More coming soon
I'm currently extending NeuroScan with:

- Deduplicated, patient-aware evaluation
- ONNX export and an inference latency benchmark
- A FastAPI service and Docker image

</td>
</tr>
</table>

## 🛠️ Tech stack

**LLMs, RAG & agents**<br/>
<img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/>
<img src="https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenAI%20API-412991?style=flat-square&logo=openai&logoColor=white"/>
<img src="https://img.shields.io/badge/Gemini%20API-8E75B2?style=flat-square&logo=googlegemini&logoColor=white"/>
<img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black"/>
<img src="https://img.shields.io/badge/Sentence%20Transformers-FF6F00?style=flat-square&logo=huggingface&logoColor=white"/>
<img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white"/>
<img src="https://img.shields.io/badge/FAISS-0467DF?style=flat-square&logo=meta&logoColor=white"/>
<img src="https://img.shields.io/badge/Hybrid%20Search%20(BM25%20%2B%20Dense)-4B5563?style=flat-square&logo=elasticsearch&logoColor=white"/>
<img src="https://img.shields.io/badge/LLM--as--a--Judge%20Eval-4B5563?style=flat-square&logo=checkmarx&logoColor=white"/>

**Deep learning & computer vision**<br/>
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white"/>
<img src="https://img.shields.io/badge/TensorFlow-FF6F00?style=flat-square&logo=tensorflow&logoColor=white"/>
<img src="https://img.shields.io/badge/Keras-D00000?style=flat-square&logo=keras&logoColor=white"/>
<img src="https://img.shields.io/badge/TensorFlow.js-FF6F00?style=flat-square&logo=tensorflow&logoColor=white"/>
<img src="https://img.shields.io/badge/timm-4B5563?style=flat-square&logo=pytorch&logoColor=white"/>
<img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white"/>
<img src="https://img.shields.io/badge/YOLO-00FFFF?style=flat-square&logo=yolo&logoColor=black"/>
<img src="https://img.shields.io/badge/Vision%20Transformers-4B5563?style=flat-square&logo=pytorch&logoColor=white"/>
<img src="https://img.shields.io/badge/Grad--CAM-4B5563?style=flat-square&logo=pytorch&logoColor=white"/>
<img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white"/>

**MLOps & deployment**<br/>
<img src="https://img.shields.io/badge/ONNX%20Runtime-005CED?style=flat-square&logo=onnx&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/Docker%20Compose-2496ED?style=flat-square&logo=docker&logoColor=white"/>
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white"/>
<img src="https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow&logoColor=white"/>
<img src="https://img.shields.io/badge/Weights%20%26%20Biases-FFBE00?style=flat-square&logo=weightsandbiases&logoColor=black"/>
<img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white"/>
<img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white"/>

**Data**<br/>
<img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/Pandas-150458?style=flat-square&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=plotly&logoColor=white"/>
<img src="https://img.shields.io/badge/Seaborn-4C72B0?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/BeautifulSoup-4B5563?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white"/>

**Languages**<br/>
<img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black"/>
<img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white"/>
<img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black"/>
<img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/>
<img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white"/>
<img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white"/>

**Backend & real-time systems**<br/>
<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white"/>
<img src="https://img.shields.io/badge/Socket.IO-010101?style=flat-square&logo=socketdotio&logoColor=white"/>
<img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white"/>
<img src="https://img.shields.io/badge/BullMQ-DC382D?style=flat-square&logo=redis&logoColor=white"/>
<img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white"/>
<img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white"/>
<img src="https://img.shields.io/badge/Prisma-2D3748?style=flat-square&logo=prisma&logoColor=white"/>
<img src="https://img.shields.io/badge/Flask-000000?style=flat-square&logo=flask&logoColor=white"/>
<img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white"/>
<img src="https://img.shields.io/badge/Zod-3E67B1?style=flat-square&logo=zod&logoColor=white"/>
<img src="https://img.shields.io/badge/REST%20APIs-4B5563?style=flat-square&logo=fastapi&logoColor=white"/>

**Frontend**<br/>
<img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB"/>
<img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white"/>
<img src="https://img.shields.io/badge/Tailwind%20CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white"/>
<img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white"/>
<img src="https://img.shields.io/badge/Zustand-443E38?style=flat-square&logo=react&logoColor=white"/>
<img src="https://img.shields.io/badge/Framer%20Motion-0055FF?style=flat-square&logo=framer&logoColor=white"/>

**Tools**<br/>
<img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white"/>
<img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white"/>
<img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black"/>
<img src="https://img.shields.io/badge/Postman-FF6C37?style=flat-square&logo=postman&logoColor=white"/>
<img src="https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white"/>

## 🏆 Leadership & certifications

- **Vice Chairperson, AI & Machine Learning Club**, DJ Sanghvi College of Engineering: leading club initiatives and organizing hands-on AI/ML workshops
- **Data Science, Machine Learning, Deep Learning & NLP Bootcamp** (Udemy): end-to-end projects across classical ML, deep learning and NLP

## 📫 Let's connect

I'm always happy to talk about ML systems, RAG, computer vision or interesting engineering problems.
Reach me at **[rachitchawda05@gmail.com](mailto:rachitchawda05@gmail.com)** or on **[LinkedIn](https://www.linkedin.com/in/rachit-chawda/)**.

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=90&section=footer" width="100%"/>
