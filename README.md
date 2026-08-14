<h1 align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&size=22&pause=1000&color=2E9EF7&center=true&vCenter=true&width=650&lines=Hi+there%2C+I'm+Kit+%F0%9F%91%8B;IT+%26+Infrastructure+%40+iCool;Pentester+%40+MONA.Host+%26+System443;Home+Lab+%2F+Self-Hosting+Enthusiast" alt="Typing SVG" />
  </a>
</h1>

### 🧭 About me
- 🔧 Security Infrastructure at **ICOOL** — hardening, access control, and infra security across branches (since 2026)
- 🛡️ Hybrid Pentester at **MONA.Host & System443** (since Mar 2026)
- 🎓 B.Eng. Software Engineering — Ho Chi Minh University of Industry and Trade (HUIT), 2026
- 🏠 Home lab tinkerer — FreeIPA, GLPI, self-hosted mail, Discord bots
- 🌏 Vietnam · vi / en / jp

<br/>

### 📫 Connect
<p align="left">
  <a href="https://www.linkedin.com/in/nthanh21/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://orcid.org/0009-0003-8014-5460"><img src="https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=white" /></a>
  <a href="mailto:nthanh@kreslab.dev"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
</p>

### 🛠️ Stack
<p align="left">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" />
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Keycloak-4D4D4D?style=flat-square&logo=keycloak&logoColor=white" />
  <img src="https://img.shields.io/badge/Kerberos%20%2F%20FreeIPA-B71C1C?style=flat-square&logo=redhat&logoColor=white" />
  <img src="https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" />
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" />
  <img src="https://img.shields.io/badge/Discord.py-5865F2?style=flat-square&logo=discord&logoColor=white" />
</p>

<br/>

### 🔐 Recent build — Zero-trust SSH SSO for a self-hosted fleet
Passwordless-first login pipeline tying **FreeIPA** (identity + Kerberos policy), **Keycloak** (SSO broker), and **step-ca** (ephemeral SSH certs) together so nobody types a long-lived credential to reach a box.

- 🪪 **FreeIPA is the single source of truth** — Keycloak federates over LDAP, no shadow users.
- ⏳ **Expired Kerberos passwords actually block login** — shipped a custom Keycloak Authenticator SPI (Java) that does a live AS-REQ against the KDC, since Keycloak's stock Kerberos support only recognizes Active Directory's error strings and silently let FreeIPA users with expired passwords straight through.
- 🔑 **Two front doors, one flow** — classic password (+TOTP, phased rollout) side by side with **WebAuthn passkeys** for tap-to-login.
- 📜 **step-ca issues short-TTL SSH certs** after SSO, trusted end-to-end from jumphost to edge fleet — no more static keys floating around.
- 🐳 Everything reproducible via `podman-compose`, config templated through `.env` so nothing sensitive touches git.

<br/>

### 🤖 Recent build — ICOOL AI Support Agent
Multi-channel Vietnamese customer-support bot for a karaoke chain, running across multiple Facebook Pages with per-page behavior, a hybrid RAG knowledge base, and a self-learning loop that mines real staff replies instead of relying purely on hand-written prompts.

- 🗂️ **Hybrid RAG over deterministic data** — pricing/branch data is pre-computed server-side (Postgres) instead of trusting the LLM to merge/reformat structured tables; knowledge-graph + vector retrieval (LightRAG/RAG-Anything) handles unstructured docs (menus, promos, policies).
- 📖 **Self-learning from real CSKH conversations** — a background job mines a "listen-only" page where staff reply directly, extracts reusable knowledge (staff-reviewed) and real phrasing style (auto-fed back as few-shot examples) on a recurring cycle.
- 📬 **One webhook, three Facebook Pages, three behaviors** — dev/staging/production pages share an adapter, including a fully silent "observe-only" mode that still captures both sides of a conversation without ever auto-replying.
- 🛡️ **Fail silent, not loud** — internal errors never leak into a customer's chat; they trigger a staff email alert instead, with full details kept server-side for debugging.
- 📊 **Ops dashboard** (Node/Express) — live conversation tracking, knowledge-graph visualization, ingestion pipeline control, and a review queue for the self-learning pipeline.

<p align="left">
  <b>Languages</b><br/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
</p>
<p align="left">
  <b>Backend</b><br/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" />
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" />
</p>
<p align="left">
  <b>LLM</b><br/>
  <img src="https://img.shields.io/badge/Claude-D97757?style=flat-square&logo=claude&logoColor=white" />
  <img src="https://img.shields.io/badge/Claude%20Agent%20SDK-D97757?style=flat-square&logo=anthropic&logoColor=white" />
  <img src="https://img.shields.io/badge/Ollama%20%2F%20Llama%203.1-000000?style=flat-square&logo=ollama&logoColor=white" />
</p>
<p align="left">
  <b>RAG / Vector Search</b><br/>
  <img src="https://img.shields.io/badge/LightRAG-4B5563?style=flat-square" />
  <img src="https://img.shields.io/badge/RAG--Anything-4B5563?style=flat-square" />
  <img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white" />
  <img src="https://img.shields.io/badge/BGE--M3%20Embeddings-4B5563?style=flat-square" />
</p>
<p align="left">
  <b>Vision / Document Processing</b><br/>
  <img src="https://img.shields.io/badge/Claude%20Vision-D97757?style=flat-square&logo=claude&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/EasyOCR-4B5563?style=flat-square" />
  <img src="https://img.shields.io/badge/Docling-4B5563?style=flat-square" />
</p>
<p align="left">
  <b>Databases</b><br/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/ScyllaDB-4A154B?style=flat-square&logo=scylladb&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />
</p>
<p align="left">
  <b>Infra / Integrations</b><br/>
  <img src="https://img.shields.io/badge/Docker%20Compose-2496ED?style=flat-square&logo=docker&logoColor=white" />
  <img src="https://img.shields.io/badge/Facebook%20Messenger%20Platform-0866FF?style=flat-square&logo=messenger&logoColor=white" />
</p>

<br/>

### 📈 Hoạt động (31 ngày gần nhất)
<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=justkiddo-21&theme=tokyo-night&hide_border=true" />
</p>

### 🔥 Streak
<p align="center">
  <img src="https://streak-stats.demolab.com/?user=justkiddo-21&theme=tokyonight&hide_border=true" />
</p>
