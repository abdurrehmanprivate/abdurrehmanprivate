<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=220&section=header&text=Abdur%20Rehman&fontSize=58&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=SOC%20Analyst%20%26%20Security%20Engineer&descSize=22&descAlignY=60" alt="Abdur Rehman, SOC Analyst and Security Engineer" width="100%"/>

<a href="https://github.com/abdurrehmanprivate">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=00E5A0&center=true&vCenter=true&width=720&lines=Detection+Engineering+%7C+SIEM+%7C+SOAR;Building+an+Agentic+AI+SOC;Digital+Forensics+%26+Reverse+Engineering;Blue+team+mindset%2C+red+team+experience" alt="Typing animation"/>
</a>

<br/>

[![Website](https://img.shields.io/badge/Portfolio-abdur--rehman.me-00E5A0?style=for-the-badge&logo=googlechrome&logoColor=black)](https://abdur-rehman.me)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdur-rehman-profile)
[![Email](https://img.shields.io/badge/Email-Get%20in%20touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:abdurrehmanprivate@gmail.com)
![Location](https://img.shields.io/badge/Islamabad-Pakistan-2c5364?style=for-the-badge&logo=googlemaps&logoColor=white)

</div>

---

## 👋 About me

BS Cybersecurity graduate from **FAST-NUCES (June 2026)**. I work across the blue-team stack: **SIEM engineering, detection pipelines, SOAR automation and digital forensics**, backed by red-team experience, so I know what attackers actually do and can build detections around it.

- 🛡️ SOC Analyst Intern at **LMKR** (Halliburton-affiliated), summer 2026
- 🧠 Built **SOCentriq**, an agentic AI SOC platform, as my Final Year Project with SnSkies
- 🎓 Dean's Honor List (Spring 2025 and Spring 2026) and Teaching Assistant for 300+ students
- 🔬 Currently deepening: detection engineering, security automation and DFIR

<br/>

## 🚀 Featured projects

<table>
<tr>
<td width="50%" valign="top">

### 🛰️ [SOCentriq](https://github.com/abdurrehmanprivate/SOCentriq)
**Agentic AI Security Operations Center** (Final Year Project)

End-to-end platform for autonomous threat detection, telemetry enrichment, threat-graph correlation and human-in-the-loop reinforcement learning.

- 8-layer Logstash pipeline expands raw events from ~15 to 160+ enriched fields (GeoIP, STIX 2.1 IOCs)
- Dynamic login anomaly scoring with AI incident summaries
- Phishing campaign correlation with Neo4j and Milvus
- Analyst feedback trains an offline RL policy that tunes alert thresholds

`Wazuh` `Zeek` `Logstash` `MISP` `Neo4j` `Milvus` `LLaMA 3.1` `React`

</td>
<td width="50%" valign="top">

### 🔐 [De-Pwned](https://github.com/abdurrehmanprivate/de-pwned-registry)
**Decentralized breach registry** (Web3 alternative to Have I Been Pwned)

Emails are hashed with SHA-256 in the browser, and only the hash ever reaches the Ethereum smart contract. No raw credentials are stored or transmitted.

- Immutable Solidity registry with permissionless reporting
- MetaMask integration for researchers and a live breach feed
- Python threat-intel seeder simulating a dark web leak

`Solidity` `Hardhat` `Ethers.js` `React` `Web3.py`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🤖 Automation Bliss
**Custom SOAR platform**

Shuffle integrated with TheHive to automate incident response. Python playbooks handle alert enrichment, MISP threat-intel lookups and automated containment, cutting time to respond on routine SOC tasks.

`Shuffle` `TheHive` `MISP` `Python`

</td>
<td width="50%" valign="top">

### 📡 SIEM Stack Deployment
**Monitoring and compliance**

Full Wazuh SIEM with Logstash for centralized monitoring across hybrid infrastructure, custom detection rules and dashboards, and a PostgreSQL evidence-tracking system behind strict firewall and ACL controls.

`Wazuh` `Logstash` `PostgreSQL` `Detection Rules`

</td>
</tr>
</table>

<details>
<summary><b>How SOCentriq works (pipeline overview)</b></summary>

```mermaid
flowchart LR
    A[Wazuh + Zeek telemetry] --> B[Logstash CTI enrichment]
    B --> C[AI SOC agents]
    C --> D[Analyst dashboard]
    D -->|confirm / false positive| E[Reward engine]
    E -->|offline RL policy| C
```

</details>

More: [portfolio site source](https://github.com/abdurrehmanprivate/abdurrehmanprivate.github.io) (Next.js, Tailwind, React Three Fiber threat-map globe).

<br/>

## 💼 Experience

| When | Role | Where |
|------|------|-------|
| Jul to Aug 2026 | **SOC Analyst Intern**: alert triage, SIEM analysis, incident documentation and escalation in a live enterprise SOC | LMKR (Halliburton-affiliated) |
| Jul to Sep 2025 | **Cybersecurity Intern, SecOps**: L1 SOC workflows on hybrid cloud with Wazuh, Logstash ingestion pipelines, vulnerability scan tracking | SNSKIES |
| Jun to Aug 2025 | **Red Teaming Intern**: penetration testing across client networks, Python tooling for automated recon and vulnerability assessment | ITSOLERA |
| Aug 2024 to Jun 2026 | **Lab Demonstrator / Teaching Assistant**: Computer Networks, Network Security, Digital Forensics, Ethical Hacking, Data Structures (300+ students) | FAST-NUCES |

<br/>

## 🧰 Toolbox

<div align="center">

<img src="https://skillicons.dev/icons?i=python,cpp,js,ts,react,nodejs,postgres,neo4j,docker,aws,linux,kali,git,githubactions,flask,tailwind,nextjs,solidity,hardhat&perline=10" alt="Tech stack icons"/>

</div>

| Area | Tools |
|------|-------|
| **Detection and response** | Wazuh, OpenSearch, Logstash, Filebeat, Zeek, TheHive, Shuffle SOAR |
| **Threat intelligence** | MISP, STIX 2.1, AbuseIPDB, MITRE ATT&CK, Neo4j, Milvus |
| **Forensics and reverse engineering** | Autopsy, FTK Imager, Sleuth Kit, Belkasoft, Ghidra, WinDbg, x86-64 assembly |
| **Offensive security** | Kali Linux, penetration testing, network recon, OWASP Top 10, API security |
| **Engineering and cloud** | Python, C++, Solidity, React, Node.js, PostgreSQL, AWS, Docker, CI/CD |

<br/>

## 🏅 Certifications

- **Certified in Cybersecurity (CC)**, ISC2 (2025)
- **AWS Academy Graduate: Microservices and CI/CD Pipeline Builder** ([verify](https://www.credly.com/go/inQbHoI9)), Dec 2025
- **API Security Fundamentals '25**, APIsec University ([verify](https://www.credly.com/badges/e8878873-3e8a-4ce2-8c4e-90e7bcda274e)), Jan 2026
- **Windows Forensics with Belkasoft**, Belkasoft (100% on the final exam), Feb 2025
- **BelkaGPT: Effective AI in DFIR**, Belkasoft (2025)
- **Architecture 1001 (x86-64) and Debuggers 1011 (WinDbg)**, OpenSecurityTraining2 (2025)
- **Ethical Hacking Essentials (EHE)**, EC-Council (2025)

<br/>

## 🎯 What I'm looking for

Roles and research in **SOC operations, detection engineering and security automation**, where I can build detections, automate response and keep learning from real incidents. If that sounds like your team, I would love to talk.

<br/>

<div align="center">

### 📫 Let's connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-abdur--rehman--profile-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdur-rehman-profile)
[![Portfolio](https://img.shields.io/badge/Portfolio-abdur--rehman.me-00E5A0?style=flat-square&logo=googlechrome&logoColor=black)](https://abdur-rehman.me)
[![Email](https://img.shields.io/badge/Email-abdurrehmanprivate%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:abdurrehmanprivate@gmail.com)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=110&section=footer" alt="" width="100%"/>

</div>
