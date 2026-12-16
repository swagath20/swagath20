<div align="center">

# Swagath BL

**Backend & AI Systems Engineer · Computer Science Undergraduate**

Trivandrum, Kerala, India

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/swagath-bl)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:kichuswagath5@gmail.com)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/swagath20)

</div>

---

### About Me

Computer Science undergraduate at **APJ Abdul Kalam Technological University (KTU)** focused on building production-minded AI systems, backend APIs, and fault-tolerant infrastructure in Python. My work centers on **agentic workflows (LangGraph)**, **hybrid retrieval-augmented generation (RAG)**, **LLM-backed FastAPI services**, and **distributed processing pipelines**.

- Building a **Distributed Video Chunking & Adaptive Streaming Pipeline** (FFmpeg, Redis, PostgreSQL) and leading backend architecture for a **Multi-Model 2D-to-3D Asset Generation Framework**
- Experienced in local-first LLM inference, multi-provider failover, human-in-the-loop safety guardrails, and retrieval evaluation
- Open to **Software Engineering** and **Backend / AI Engineering** internships and roles

---

### Featured Engineering Projects

#### 1. [SentinelFlow](https://github.com/swagath20/sentinelflow) — Local-First Autonomous Incident Response Agent
> SRE log-triage and remediation agent with hybrid RAG grounding and operator safety guardrails.
- **Agentic Routing:** Built a **LangGraph** state machine that routes routine server errors to a fast triage path and escalates critical tracebacks to deeper reasoning.
- **Hybrid Retrieval & Reranking:** Combined **Qdrant** vector search and **BM25** keyword retrieval via Reciprocal Rank Fusion (RRF) with cross-encoder reranking against incident runbooks, backed by automated hit-rate and context-relevance evaluation scripts.
- **Guardrails & Local Inference:** Enforced human-in-the-loop approval for mutating/destructive commands inside a **Streamlit** operator console while running **Qwen2.5-Coder-7B** locally via LM Studio with zero external API cost.

#### 2. [Cogniscope](https://github.com/swagath20) — Adaptive ML Knowledge Diagnostic Platform
> Full-stack diagnostic learning system that traces wrong answers back to prerequisite concept gaps.
- **Closed Diagnostic Loop:** Combines LLM-based misconception detection, targeted explanations, dynamically generated retest questions, and difficulty-weighted before/after mastery scoring.
- **Resilient Backend Architecture:** Built with **React**, **FastAPI**, **Pydantic**, and **SQLite**, featuring multi-LLM failover (**Google Gemini** primary, **Groq** fallback) and session-scoped state isolation for concurrent users.

#### 3. Distributed Video Chunking & Adaptive Streaming Pipeline *(In Progress)*
> Fault-tolerant media transcoding pipeline built for parallel container execution.
- Splits uploaded videos into keyframe-aligned chunks, transcodes them concurrently across worker containers using **FFmpeg**, and assembles adaptive-bitrate **HLS** streams.
- Architected with direct-to-object-storage uploads (pre-signed URLs), a **Redis** task queue, **PostgreSQL** job-state tracking, and a heartbeat watchdog that re-queues chunks upon worker failure.

#### 4. Adaptive AI Framework for Multi-Model 2D-to-3D Asset Generation *(Final Year Project)*
> End-to-end system converting 2D images into optimized, viewable 3D meshes.
- Serving as **Backend Lead** in a 4-engineer team (Frontend, Backend, AI, Mesh), defining the shared API response envelope, database schema, and service integration contracts.

---

### Tech Stack

**Languages**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=postgresql&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript_ES6+-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)

**Backend & Frontend**  
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=flat-square&logo=react&logoColor=black)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![REST APIs](https://img.shields.io/badge/REST_APIs-02569B?style=flat-square&logo=fastapi&logoColor=white)

**AI, Agents & Computer Vision**  
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Qdrant](https://img.shields.io/badge/Qdrant_Vector_DB-DC244C?style=flat-square&logo=qdrant&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google_Gemini-8E75B2?style=flat-square&logo=googlegemini&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![MediaPipe](https://img.shields.io/badge/MediaPipe-0097A7?style=flat-square&logo=google&logoColor=white)

**Databases, Cloud & Tools**  
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase_Firestore-FFCA28?style=flat-square&logo=firebase&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)
![Linux](https://img.shields.io/badge/Linux_/_Bash-FCC624?style=flat-square&logo=linux&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=flat-square&logo=render&logoColor=black)

---

### Education & Virtual Experience

- **B.Tech in Computer Science and Engineering** — APJ Abdul Kalam Technological University (KTU), Kerala *(Expected 2027)*
- **Walmart Global Tech (Forage Job Simulation)** — Implemented data-processing workflows and Python/SQLite ETL pipelines
- **Skyscanner Front-End Engineering (Forage Job Simulation)** — Built responsive UI components, integrated API endpoints, and managed client state logic

---

### GitHub Activity

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=swagath20&show_icons=true&theme=github_dark&hide_border=true" alt="Swagath's GitHub Stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=swagath20&layout=compact&theme=github_dark&hide_border=true" alt="Top Languages" />

</div>
