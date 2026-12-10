# Zahra Roshani

**Backend & AI Engineer** — Python · Django · FastAPI · Voice AI

I'm a backend engineer with 2 years of experience, remote and on-site. At Separs I build the backends of two live education products and a Persian AI voice agent for phone support. I'm a final-year Computer Science student at Shahid Beheshti University.

## Now

- **Separstel** — a Persian AI phone agent for business support lines (demo stage). A call arrives over SIP, a LiveKit agent runs speech-to-text → LLM → text-to-speech, and each call loads its agent's persona from the platform, so one worker serves many businesses.
- **Bavarland** and **yaadme** — backends for two education products with real users.

## Featured work

**Separstel — AI voice agent** · Separs · private  
Designed and built the agent from scratch: v1 on Asterisk ARI/RTP with swappable STT/LLM/TTS interfaces, v2 on LiveKit + SIP with per-call configuration. Chose providers by benchmarking Persian accuracy and time to first audio, and kept a decision log of every choice.  
*Python, LiveKit, SIP, Asterisk ARI, Deepgram, OpenRouter, ElevenLabs, Gemini TTS, Docker, Redis*

**[Bavarland](https://bavarland.com)** — study platform for students · Separs  
Built the whole backend: study camps, academy, planning, exams, expert and consultant roles, OTP login, and BigBlueButton for online camp sessions. Live with real users.  
*Django, PostgreSQL, Docker*

**[yaadme](http://app.yaadme.ir)** — gamified learning for students and parents · Separs  
Built the whole backend: quizzes, parent-defined missions, a coin and diamond economy, a shop with orders and stock, referrals, and bulk question import from Excel. Live with real users.  
*Django, PostgreSQL, Docker*

**Industrial intrusion detection system** · university–industry project · private  
Real-time attack detection for power-grid OT/SCADA networks: PCAP flow engine with 60+ statistical features, deep packet inspection for Modbus, DNP3 and IEC 60870-5, JWT + RBAC, and a UDP → Redis → WebSocket pipeline to a live dashboard.  
*Django REST Framework, PostgreSQL, Redis, Scapy, Next.js*

**Cover Techs** — cyber-insurance startup · backend developer  
Turned insurance business rules (premium calculation, coverage rules, pricing) into Django models and services, and built REST APIs for policy and customer management.  
*Django, Django REST Framework, PostgreSQL*

**Smart Pricing crawler service** · Parsian · remote, part-time, 2025  
FastAPI service that returns structured restaurant menus, with a layered design and a four-step fallback (internal API → embedded JSON → HTML → Playwright) so it keeps working when a page changes.  
*FastAPI, Pydantic, Playwright, Docker*

**Active learning for an MLOps platform** · SBU VisionLab  
Images the model labels below a confidence threshold go to an expert to double-check, run as a Kubeflow-style pipeline job on Kubernetes.  
*Python, Kubernetes*

Most of my work lives in private company repositories. I'm happy to walk through the architecture in an interview.

## Tech stack

- **Languages:** Python, TypeScript, JavaScript, SQL, Go
- **Backend:** Django, Django REST Framework, FastAPI, Celery, REST, gRPC
- **Data and messaging:** PostgreSQL, Redis, Kafka, RabbitMQ
- **AI / LLM:** RAG, function calling, LangChain, LangGraph, LlamaIndex, pgvector, Qdrant, vLLM, Hugging Face Transformers, PyTorch, Ragas, Langfuse
- **Voice AI:** LiveKit, SIP/RTP, Asterisk ARI, Deepgram, Whisper, ElevenLabs, Gemini TTS, VAD
- **MLOps and infrastructure:** Docker, Kubernetes, Kubeflow, MLflow, GitHub Actions, Nginx, Linux, Prometheus, Grafana, OpenTelemetry

## Contact

- Email: zahraroshani973@gmail.com
- LinkedIn: [linkedin.com/in/zahraroshani](https://www.linkedin.com/in/zahraroshani/)
- Open to AI engineering and backend roles, full-time or contract, remote or on-site.
