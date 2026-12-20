
<!-- ================= HEADER ================= -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=190&section=header&text=Vu%20Thanh%20Trung&fontSize=38&fontColor=ffffff&animation=fadeIn&fontAlignY=35" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=19&duration=3000&pause=1000&color=00D9A5&center=true&vCenter=true&width=500&lines=Information+Security+Student;Application+Security;Security+Research+%26+Automation" alt="Typing animation" />

<br/>

**Information Security Student @ UEH**

Application Security · Cloud Security · Security Automation 

<br/>

<img src="https://komarev.com/ghpvc/?username=trungvt1108&style=flat-square&color=0e9f8a&label=Profile+Views" />

</div>

---

<!-- ================= ABOUT ME ================= -->

## About Me

Hi, I'm **Vu Thanh Trung**, a third-year Information Security student at the **University of Economics Ho Chi Minh City (UEH)**, Vietnam.

I build tools to investigate suspicious files and catch configuration changes. My latest project, [CloudGuard](https://github.com/trungvt1108/CloudGuard), explores how to verify an S3 configuration change when the original request times out.

Outside university, I spend time practicing CTF challenges, exploring bug bounty programs, reviewing source code, and working on personal cybersecurity projects.

- Education: University of Economics Ho Chi Minh City (UEH)
- Major: Information Security
- Based in: Ho Chi Minh City, Vietnam
- Interests: Application Security, Malware Analysis and Security Research
- Currently learning: DevSecOps and Secure Software Development
- Career interests: Penetration Testing and Cybersecurity Engineering

<!-- ================= AREAS OF INTEREST ================= -->

## Areas of Interest

<p>
  <img src="https://img.shields.io/badge/Web%20Security-0D1117?style=flat-square&logo=owasp&logoColor=white" />
  <img src="https://img.shields.io/badge/Penetration%20Testing-0D1117?style=flat-square&logo=kalilinux&logoColor=white" />
  <img src="https://img.shields.io/badge/Malware%20Analysis-0D1117?style=flat-square&logo=virustotal&logoColor=white" />
  <img src="https://img.shields.io/badge/Security%20Automation-0D1117?style=flat-square&logo=python&logoColor=3776AB" />
  <img src="https://img.shields.io/badge/AI%20Security-0D1117?style=flat-square&logo=openai&logoColor=white" />
</p>

<!-- ================= TECH STACK ================= -->

## Tech Stack

**Languages & Scripting**

<p>
  <img src="https://skillicons.dev/icons?i=python,cs,bash,js&theme=dark" alt="Programming languages" />
</p>

**Development Tools & Platforms**

<p>
  <img src="https://skillicons.dev/icons?i=linux,git,github,githubactions,docker,terraform,fastapi,vscode&theme=dark" alt="Linux, Git, GitHub, GitHub Actions, Docker, Terraform, FastAPI and VS Code" />
</p>

**Security Tools**

<p>
  <img src="https://img.shields.io/badge/Burp%20Suite-FF6633?style=flat-square&logo=burpsuite&logoColor=white" />
  <img src="https://img.shields.io/badge/Wireshark-1679A7?style=flat-square&logo=wireshark&logoColor=white" />
  <img src="https://img.shields.io/badge/Nmap-0D1117?style=flat-square" />
  <img src="https://img.shields.io/badge/YARA--X-0D1117?style=flat-square" />
  <img src="https://img.shields.io/badge/VMware-607078?style=flat-square&logo=vmware&logoColor=white" />
  <img src="https://img.shields.io/badge/Ollama-0D1117?style=flat-square&logo=ollama&logoColor=white" />
</p>

<!-- ================= FEATURED PROJECTS ================= -->

## Featured Projects

### 01. [CloudGuard](https://github.com/trungvt1108/CloudGuard) · Cloud Security

What happens when an S3 configuration update times out? I built CloudGuard to track changes to S3 Block Public Access settings, show operators exactly what would change, and verify the result after approval. If a write times out, a fresh read and a separate approval are required before a replacement plan can run.

[![CloudGuard console showing registered buckets and Block Public Access settings](https://raw.githubusercontent.com/trungvt1108/CloudGuard/v2.1.0/docs/assets/cloudguard-v2-console.png)](https://github.com/trungvt1108/CloudGuard/releases/tag/v2.1.0)

In **30 paired simulations** with normal event delivery, targeted retries cut p95 detection time from **331 to 198 seconds**. Both methods verified 2,280 of 2,400 cases. The remaining 120 had persistent read failures.

**Stack:** Python, FastAPI, SQLite, Boto3, Terraform, Docker, GitHub Actions.

[Demo video (MP4)](https://github.com/trungvt1108/CloudGuard/releases/download/v2.1.0/cloudguard-v2.1-demo.mp4) · [Benchmark results](https://github.com/trungvt1108/CloudGuard/blob/v2.1.0/docs/RESULTS_V2.md) · [Windows & Linux CI](https://github.com/trungvt1108/CloudGuard/actions/runs/50608422613)

---

### 02. [Malware GPT](https://github.com/trungvt1108/malware-gpt)

A local-first malware investigation workbench designed to support security analysis without relying on cloud services.

- Static file analysis and YARA-X rule matching.
- Extraction and organization of indicators of compromise (IOCs).
- Analysis of imported behavioral reports.
- Local LLM integration for assisted analysis.
- Web interface, CLI and structured security reports.

**Technologies:** Python, React, SQLite, YARA-X, Ollama.

---

### 03. [MCP Injection Arena](https://github.com/trungvt1108/MCP-Injection-Arena)

A personal research project exploring security risks associated with AI systems and the Model Context Protocol (MCP).

The project focuses on learning about prompt injection, trust boundaries and security considerations in AI-integrated environments.

**Language:** Python.

---

### 04. [Personal Cyber Lab](https://github.com/trungvt1108/Personal-cyber-lab)

My personal laboratory for practicing cybersecurity concepts and experimenting with security tools.

- Hands-on cybersecurity exercises.
- Security monitoring and experimentation.
- Infrastructure and automation practice.
- Technical documentation and research notes.

**Language:** Python.

---

### 05. [Web Security Testing for Pentest](https://github.com/trungvt1108/web-test-vulnerability-for-pentest)

A full-stack web application built as a controlled environment for learning web application security.

- Web application security experimentation.
- HTTP request and response analysis.
- Docker-based development environment.
- Practice with common web security concepts.

**Technologies:** React, FastAPI, PostgreSQL, Docker.

---

### 06. [Automated Vulnerability Scanner](https://github.com/trungvt1108/Automated-Vulnerability-Scanner)

A learning project exploring automation in vulnerability assessment and security analysis.

The project helps me understand how security checks can be organized and automated within authorized testing environments.

**Language:** Python.

---

### 07. [AI Threat Detection](https://github.com/trungvt1108/ai-threat-detectionv1)

An experimental project exploring the application of artificial intelligence to cybersecurity threat detection.

Built as part of my personal learning in AI-assisted security analysis and threat detection.

**Language:** Python.

<!-- ================= SECURITY PRACTICE ================= -->

## Security Research & Practice

I practice cybersecurity through personal labs, CTF challenges, and authorized security research.

**Learning platforms**

- PortSwigger Web Security Academy
- picoCTF

**Bug bounty platforms explored**

- HackerOne
- Bugcrowd
- YesWeHack
- HackenProof

My current focus is on web application security, source code review, understanding vulnerability root causes, and improving my technical reporting skills.

All security testing is limited to authorized environments and applicable program scopes.

<!-- ================= CURRENTLY LEARNING ================= -->

## Currently Learning

- Web application security and secure code review
- Malware analysis and digital forensics
- Security automation with Python
- DevSecOps and CI/CD security
- AI application security

<!-- ================= GITHUB STATS ================= -->

## GitHub Statistics

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=trungvt1108&show_icons=true&theme=github_dark&hide_border=true&bg_color=0D1117&title_color=00D9A5&icon_color=00D9A5&text_color=C9D1D9" alt="GitHub Statistics" />

<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=trungvt1108&layout=compact&theme=github_dark&hide_border=true&bg_color=0D1117&title_color=00D9A5&text_color=C9D1D9" alt="Top Languages" />

</div>

<!-- ================= PEPE GIF ================= -->

<div align="center">

<img src="pepe-hacker-hacker-man.gif" width="180" alt="Pepe Hacker" />

</div>

<!-- ================= CONTRIBUTION SNAKE ================= -->

## Contribution Activity

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/trungvt1108/trungvt1108/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/trungvt1108/trungvt1108/output/github-contribution-grid-snake.svg" />
  <img src="https://raw.githubusercontent.com/trungvt1108/trungvt1108/output/github-contribution-grid-snake-dark.svg" alt="GitHub Contribution Snake" width="100%" />
</picture>

</div>

<!-- ================= CONTACT ================= -->

## Contact

Feel free to reach out about cybersecurity projects, research, or career opportunities.

<p>
  <a href="mailto:thanhtrungsn2021@gmail.com">
    <img src="https://img.shields.io/badge/Email-EA4335?style=flat-square&logo=gmail&logoColor=white" />
  </a>
  <a href="https://github.com/trungvt1108">
    <img src="https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white" />
  </a>
</p>

<!-- ================= FOOTER ================= -->

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=100&section=footer" width="100%" />

<sub>Always learning. Always improving.</sub>

</div>
