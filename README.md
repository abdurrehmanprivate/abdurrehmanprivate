<div align="center">

<img src="./assets/banner.svg" alt="Abdur Rehman, SOC Analyst and Security Engineer" width="100%"/>

<a href="https://abdur-rehman.me">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=20&pause=1200&color=00E5A0&center=true&vCenter=true&width=720&lines=Building+an+Agentic+AI+SOC;Turning+raw+logs+into+detections;Blue+team+mindset%2C+red+team+experience;Forensics+%26+security+automation" alt="Typing animation"/>
</a>

<br/>

[![Portfolio](https://img.shields.io/badge/Portfolio-abdur--rehman.me-00E5A0?style=for-the-badge&logo=googlechrome&logoColor=black)](https://abdur-rehman.me)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdur-rehman-profile)
[![Email](https://img.shields.io/badge/Email-Get%20in%20touch-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:abdurrehmanprivate@gmail.com)

</div>

<br/>

```console
abdur@soc:~$ whoami
Abdur Rehman, SOC Analyst & Security Engineer, Islamabad

abdur@soc:~$ cat about.txt
BS Cybersecurity, FAST-NUCES.
I live on the blue-team side: SIEM engineering, detection pipelines,
SOAR automation and digital forensics. Hands-on offensive work taught me
what attackers actually do, so I build detections around real behaviour.

abdur@soc:~$ ls ~/focus
detection-engineering/   soc-automation/   dfir/   agentic-soc/

abdur@soc:~$ echo $GOAL
Detect early. Automate the boring parts. Learn from every incident.
```

<br/>

## 🧰 Arsenal

**🛡️ Detect and respond**

![Wazuh](https://img.shields.io/badge/Wazuh-005571?style=flat-square)
![OpenSearch](https://img.shields.io/badge/OpenSearch-005EB8?style=flat-square&logo=opensearch&logoColor=white)
![Logstash](https://img.shields.io/badge/Logstash-00A9E5?style=flat-square&logo=logstash&logoColor=white)
![Zeek](https://img.shields.io/badge/Zeek-F28C28?style=flat-square)
![TheHive](https://img.shields.io/badge/TheHive-F5A623?style=flat-square)
![Shuffle SOAR](https://img.shields.io/badge/Shuffle%20SOAR-6C47FF?style=flat-square)
![MISP](https://img.shields.io/badge/MISP-1E88E5?style=flat-square)
![MITRE ATT&CK](https://img.shields.io/badge/MITRE%20ATT%26CK-C8102E?style=flat-square)

**🔬 Forensics and reverse engineering**

![Autopsy](https://img.shields.io/badge/Autopsy-2D3E50?style=flat-square)
![FTK Imager](https://img.shields.io/badge/FTK%20Imager-455A64?style=flat-square)
![Belkasoft](https://img.shields.io/badge/Belkasoft-D32F2F?style=flat-square)
![Ghidra](https://img.shields.io/badge/Ghidra-B71C1C?style=flat-square)
![WinDbg](https://img.shields.io/badge/WinDbg-0078D6?style=flat-square&logo=windows&logoColor=white)
![x86-64 ASM](https://img.shields.io/badge/x86--64%20ASM-37474F?style=flat-square)

**⚔️ Offensive**

![Kali Linux](https://img.shields.io/badge/Kali%20Linux-557C94?style=flat-square&logo=kalilinux&logoColor=white)
![Pentesting](https://img.shields.io/badge/Penetration%20Testing-8E0000?style=flat-square)
![OWASP](https://img.shields.io/badge/OWASP%20Top%2010-000000?style=flat-square&logo=owasp&logoColor=white)
![API Security](https://img.shields.io/badge/API%20Security-3F51B5?style=flat-square)

**💻 Build**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=flat-square&logo=neo4j&logoColor=white)
![Solidity](https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

<br/>

## 🚀 Things I've built

<table>
<tr>
<td width="50%" valign="top">

### 🛰️ [SOCentriq](https://github.com/abdurrehmanprivate/SOCentriq)
**An agentic AI Security Operations Center** (Final Year Project)

Autonomous threat detection, telemetry enrichment, threat-graph correlation and human-in-the-loop reinforcement learning, in one platform.

- 8-layer Logstash pipeline: ~15 raw fields become 160+ enriched ones
- Login anomaly scoring with AI incident summaries
- Phishing campaigns linked across hosts with Neo4j and Milvus
- Analyst feedback trains an RL policy that tunes alert thresholds

`Wazuh` `Zeek` `Logstash` `MISP` `Neo4j` `Milvus` `React`

</td>
<td width="50%" valign="top">

### 🔐 [De-Pwned](https://github.com/abdurrehmanprivate/de-pwned-registry)
**A decentralized "Have I Been Pwned"**

Emails are hashed in your browser and only the hash ever touches the Ethereum smart contract. No raw credentials are stored or sent anywhere.

- Immutable Solidity breach registry
- Permissionless reporting through MetaMask
- Python seeder that simulates a dark web leak

`Solidity` `Hardhat` `Ethers.js` `React` `Web3.py`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🤖 Automation Bliss
**A custom SOAR platform**

Shuffle plus TheHive, with Python playbooks for alert enrichment, MISP lookups and automated containment, so routine incidents resolve faster.

</td>
<td width="50%" valign="top">

### 📡 SIEM Stack
**Hybrid-infrastructure monitoring**

Wazuh and Logstash deployment with custom detection rules, dashboards and a PostgreSQL evidence tracker behind strict firewall and ACL controls.

</td>
</tr>
</table>

<details>
<summary><b>🧠 How SOCentriq thinks (pipeline)</b></summary>

```mermaid
flowchart LR
    A[Wazuh + Zeek telemetry] --> B[Logstash CTI enrichment]
    B --> C[AI SOC agents]
    C --> D[Analyst dashboard]
    D -->|confirm / false positive| E[Reward engine]
    E -->|offline RL policy| C
```

</details>

Also: a [portfolio site](https://github.com/abdurrehmanprivate/abdurrehmanprivate.github.io) with a 3D threat-map globe and a live SOC event stream (Next.js, Tailwind, React Three Fiber).

<br/>

## 🧠 Core knowledge

- 🔐 **Cryptography and PKI:** symmetric and asymmetric crypto, hashing, digital signatures, TLS, IPsec and VPNs
- 🌐 **Network traffic analysis:** packet capture with Wireshark and Scapy, firewalls, ACLs, DoS and MITM attack patterns
- 🎯 **Attack frameworks:** MITRE ATT&CK, the Cyber Kill Chain, OSINT and reconnaissance, vulnerability analysis
- 🧬 **Digital forensics:** data acquisition, NTFS and MFT analysis, Windows registry, data-hiding techniques, evidence validation
- 🔩 **Low-level and reverse engineering:** x86 assembly, stack and memory behaviour, debugging, malware analysis
- ⚙️ **Systems:** OS internals (processes, threads, IPC, synchronization), parallel and distributed computing, algorithms and data structures
- ⛓️ **Blockchain security:** smart contracts, consensus, privacy-preserving design

<div align="center">

🎓 Lab TA for networks, network security, forensics and ethical hacking, mentoring 300+ students &nbsp;|&nbsp; 🏆 Dean's Honor List

</div>

<br/>
## 🏅 Certified

[![ISC2 CC](https://img.shields.io/badge/ISC2-Certified%20in%20Cybersecurity-00A3E0?style=flat-square)](https://www.isc2.org/certifications/cc)
[![AWS Academy](https://img.shields.io/badge/AWS%20Academy-Microservices%20%26%20CI%2FCD-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white)](https://www.credly.com/go/inQbHoI9)
[![APIsec](https://img.shields.io/badge/APIsec-API%20Security%20Fundamentals-5B3CC4?style=flat-square)](https://www.credly.com/badges/e8878873-3e8a-4ce2-8c4e-90e7bcda274e)
![Belkasoft](https://img.shields.io/badge/Belkasoft-Windows%20Forensics-D32F2F?style=flat-square)
![Belkasoft](https://img.shields.io/badge/Belkasoft-BelkaGPT%20for%20DFIR-D32F2F?style=flat-square)
![OST2](https://img.shields.io/badge/OpenSecurityTraining2-x86--64%20%2B%20WinDbg-1B5E20?style=flat-square)
![EC-Council](https://img.shields.io/badge/EC--Council-Ethical%20Hacking%20Essentials-E53935?style=flat-square)

<br/>

<div align="center">

### 📫 Let's talk detections

Always up for a conversation about detection engineering, security automation and DFIR.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-abdur--rehman--profile-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/abdur-rehman-profile)
[![Portfolio](https://img.shields.io/badge/Portfolio-abdur--rehman.me-00E5A0?style=flat-square&logo=googlechrome&logoColor=black)](https://abdur-rehman.me)
[![Email](https://img.shields.io/badge/Email-abdurrehmanprivate%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:abdurrehmanprivate@gmail.com)

</div>
