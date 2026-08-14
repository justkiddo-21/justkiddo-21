<h1 align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&size=22&pause=1000&color=2E9EF7&center=true&vCenter=true&width=650&lines=Hi+there%2C+I'm+Kit+%F0%9F%91%8B;IT+%26+Infrastructure+%40+iCool;Pentester+%40+MONA.Host+%26+System443;Home+Lab+%2F+Self-Hosting+Enthusiast" alt="Typing SVG" />
  </a>
</h1>

### 🧭 About me
- 🔧 Security Infrastructure at **ICOOL** — hardening, access control, and infra security across branches (since )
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
