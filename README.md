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

| Category | Tools |
|---|---|
| **Languages** | ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white) ![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white) ![C](https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=white) |
| **Identity & Security** | ![Keycloak](https://img.shields.io/badge/Keycloak-4D4D4D?style=flat-square&logo=keycloak&logoColor=white) ![Kerberos/FreeIPA](https://img.shields.io/badge/Kerberos%20%2F%20FreeIPA-B71C1C?style=flat-square&logo=redhat&logoColor=white) |
| **Infrastructure** | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) ![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black) |
| **Tooling** | ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![Discord.py](https://img.shields.io/badge/Discord.py-5865F2?style=flat-square&logo=discord&logoColor=white) |

<br/>

### 🚀 Main On-going Projects

#### 🔐 Zero-Trust SSH for the Edge Fleet — CA-Backed SSO, Thin-Bastion Design
A passwordless-first SSH access model for a self-hosted edge fleet, tying **FreeIPA** (identity + Kerberos policy), **Keycloak** (SSO broker — password+TOTP alongside WebAuthn passkeys) and **Smallstep-CA** (short-lived SSH certificate issuance) into one login flow. A custom Keycloak authenticator closes a real gap in its stock Kerberos support — Keycloak only recognizes Active Directory's expired-password error, so it was silently letting FreeIPA users with expired credentials straight through; the fix does a live check against the KDC instead. Hosts trust ephemeral certificates rather than long-lived keys, and a thin bastion just relays sessions that are already authenticated.

<p align="left">
  <b>Identity & PKI</b><br/>
  <img src="https://img.shields.io/badge/Keycloak-4D4D4D?style=flat-square&logo=keycloak&logoColor=white" />
  <img src="https://img.shields.io/badge/FreeIPA-B71C1C?style=flat-square&logo=redhat&logoColor=white" />
  <img src="https://img.shields.io/badge/Smallstep--CA-4B5563?style=flat-square" />
</p>
<p align="left">
  <b>Auth Protocols</b><br/>
  <img src="https://img.shields.io/badge/Kerberos-4B5563?style=flat-square" />
  <img src="https://img.shields.io/badge/LDAPs-4B5563?style=flat-square" />
</p>
<p align="left">
  <b>Edge & Network</b><br/>
  <img src="https://img.shields.io/badge/Cloudflare%20Zero--Trust-F38020?style=flat-square&logo=cloudflare&logoColor=white" />
  <img src="https://img.shields.io/badge/Cloudflare%20Tunnel%20%26%20Mesh-F38020?style=flat-square&logo=cloudflare&logoColor=white" />
  <img src="https://img.shields.io/badge/Traefik-24A1C1?style=flat-square&logo=traefikproxy&logoColor=white" />
  <img src="https://img.shields.io/badge/Podman-892CA0?style=flat-square&logo=podman&logoColor=white" />
</p>
<p align="left">
  <b>Languages</b><br/>
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" />
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" />
</p>

<br/>

#### 🤖 Hybrid-RAG Support Agent
A Vietnamese-language customer-support agent for a multi-branch karaoke chain, running across several Facebook Pages behind a single webhook with per-page behavior. Deterministic data — pricing, branch details — comes straight from Postgres instead of being reconstructed by the model, while a hybrid RAG layer (LightRAG + RAG-Anything over BGE-M3 embeddings) covers everything unstructured: menus, promos, policy docs. A background job mines real staff replies from a silent observe-only page to keep both the knowledge base and response style current, and failures are designed to fail silent to the customer with alerts routed to staff instead.

<p align="left">
  <b>RAG & Embeddings</b><br/>
  <img src="https://img.shields.io/badge/LightRAG-4B5563?style=flat-square" />
  <img src="https://img.shields.io/badge/RAG--Anything-4B5563?style=flat-square" />
  <img src="https://img.shields.io/badge/BAAI%2Fbge--m3-FFD21E?style=flat-square&logo=huggingface&logoColor=black" />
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
  <img src="https://img.shields.io/badge/Ollama%2FLlama%203.1-000000?style=flat-square&logo=ollama&logoColor=white" />
</p>
<p align="left">
  <b>Vision & Document Processing</b><br/>
  <img src="https://img.shields.io/badge/Claude%20Vision-D97757?style=flat-square&logo=claude&logoColor=white" />
  <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" />
  <img src="https://img.shields.io/badge/EasyOCR-4B5563?style=flat-square" />
  <img src="https://img.shields.io/badge/Docling-4B5563?style=flat-square" />
</p>
<p align="left">
  <b>Databases</b><br/>
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img src="https://img.shields.io/badge/ScyllaDB-2D2D2D?style=flat-square&logo=scylladb&logoColor=white" />
  <img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />
</p>
<p align="left">
  <b>Deployment</b><br/>
  <img src="https://img.shields.io/badge/Cloudflared%20Tunnel%20%26%20Mesh-F38020?style=flat-square&logo=cloudflare&logoColor=white" />
  <img src="https://img.shields.io/badge/Podman-892CA0?style=flat-square&logo=podman&logoColor=white" />
</p>

<br/>

### 📊 GitHub Stats
<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=justkiddo-21&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=justkiddo-21&layout=compact&theme=tokyonight&hide_border=true" />
</p>

### 📈 Hoạt động (31 ngày gần nhất)
<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=justkiddo-21&theme=tokyo-night&hide_border=true" />
</p>

### 🔥 Streak
<p align="center">
  <img src="https://streak-stats.demolab.com/?user=justkiddo-21&theme=tokyonight&hide_border=true" />
</p>
