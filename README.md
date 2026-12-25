<div align="left">

# Hi, I'm Athilla Zaidan 👋

**Penultimate Computer Science Student @ Institut Teknologi Bandung**  
Specializing in **Software Engineering** & **AI / ML** — currently diving into **MLOps & Infrastructure**.

<p>
  <a href="https://athilla.tech">
    <img src="https://img.shields.io/badge/Portfolio-athilla.tech-111827?style=for-the-badge&logo=globe&logoColor=white" alt="Portfolio" />
  </a>
  <a href="https://www.linkedin.com/in/AthillaZaidan">
    <img src="https://img.shields.io/badge/LinkedIn-AthillaZaidan-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
</p>

</div>

---

## 🏆 Award-Winning Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <p>
        <img src="https://img.shields.io/badge/1ST%20NATIONAL%20WINNER-Garuda%20Hacks%207.0-1E293B?style=for-the-badge&labelColor=D97706" alt="1st National Winner - Garuda Hacks 7.0" />
      </p>
      <b><a href="https://github.com/AthillaZaidan/SafeTrip">SafeTrip</a></b> — Real-time railway CCTV safety system with human-in-the-loop alerting and VLM-assisted post-incident investigation.<br /><br />
      <a href="./assets/arch/safetrip.svg">
        <img src="./assets/arch/safetrip.svg" alt="SafeTrip Architecture" width="100%" />
      </a><br /><br />
      <b>Highlights:</b> Live intrusion, person-down &amp; crowd-compression detection + automated evidence timelines.<br /><br />
      <code>Python</code> <code>YOLO11</code> <code>ByteTrack</code> <code>OpenCV</code> <code>Qwen3 4B</code> <code>Gemini VLM</code>
      <br /><br />
      <details>
        <summary>Technical details</summary>
        <ul>
          <li>Detects restricted-zone intrusion, person-down, and crowd compression in real time using YOLO11 + ByteTrack tracking with temporal rule confirmation, exporting explainable alerts with evidence clips.</li>
          <li>Post-incident investigation pipeline where Qwen3 4B turns passenger reports into search attributes and a Gemini VLM verifies candidate CCTV clips for a human-verified timeline.</li>
        </ul>
      </details>
    </td>
    <td width="50%" valign="top">
      <p>
        <img src="https://img.shields.io/badge/2ND%20NATIONAL%20WINNER-Compfest%2018%20UI-1E293B?style=for-the-badge&labelColor=64748B" alt="2nd National Winner - Compfest 18 UI" />
      </p>
      <b><a href="https://github.com/AthillaZaidan/Fishora">Fishora</a></b> — AI catch-intelligence platform combining gated vision classification with a source-cited writer–critic RAG pipeline.<br /><br />
      <a href="./assets/arch/fishora.svg">
        <img src="./assets/arch/fishora.svg" alt="Fishora Architecture" width="100%" />
      </a><br /><br />
      <b>Metrics:</b> <b>86%</b> field accuracy · <b>1.6%</b> confident error (down from 21.3%) · <b>100%</b> evidence-supported claims.<br /><br />
      <code>DINOv3</code> <code>RAG</code> <code>Agentic Workflow</code> <code>PGVector</code>
      <br /><br />
      <details>
        <summary>Technical details</summary>
        <ul>
          <li>Gated DINOv3 classifier reaches 86% field-photo accuracy, rejects all non-fish images, and cuts confident errors from 21.3% to 1.6% at 3.9 images/s on CPU.</li>
          <li>Writer–critic RAG pipeline generates source-cited fish knowledge cards, backed by an LLM-as-a-judge eval framework that lifted evidence-supported claims from 53% to 100%.</li>
        </ul>
      </details>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p>
        <img src="https://img.shields.io/badge/3RD%20INTERNATIONAL-PRS%20ITS%202026-1E293B?style=for-the-badge&labelColor=B45309" alt="3rd International Winner - PRS ITS 2026" />
      </p>
      <b><a href="https://github.com/IndomaretLabtekV/prs-its-2026">Healthcare Claim Fraud Ranking</a></b> — Leakage-free fraud ranking ensemble built for a strict 5% audit budget across 160K+ insurance claims.<br /><br />
      <a href="./assets/arch/prs-its.svg">
        <img src="./assets/arch/prs-its.svg" alt="Healthcare Claim Fraud Ranking Architecture" width="100%" />
      </a><br /><br />
      <b>Metrics:</b> <b>0.9705</b> OOF Normalized Recall@5% · caught <b>7,772</b> fraud claims in 8,008 audits.<br /><br />
      <code>Python</code> <code>CatBoost</code> <code>LightGBM</code> <code>XGBoost</code> <code>scikit-learn</code>
      <br /><br />
      <details>
        <summary>Technical details</summary>
        <ul>
          <li>Designed leakage-free grouped cross-validation across 17,906 duplicate claims over 160K+ insurance records.</li>
          <li>CatBoost ensemble achieved 0.9705 OOF Normalized Recall@5%, maximizing fraud capture under a 5% audit cap.</li>
        </ul>
      </details>
    </td>
    <td width="50%" valign="top">
      <p>
        <img src="https://img.shields.io/badge/1ST%20HONORABLE%20MENTION-HOLOGY%209.0%20UB-1E293B?style=for-the-badge&labelColor=0D9488" alt="1st Honorable Mention - HOLOGY 9.0 UB" />
      </p>
      <b><a href="https://github.com/IndomaretLabtekV/hology">Paddy Field Segmentation</a></b> — High-resolution Pleiades satellite imagery segmentation with spatial validation and D4 test-time augmentation.<br /><br />
      <a href="./assets/arch/hology.svg">
        <img src="./assets/arch/hology.svg" alt="HOLOGY 9.0 Architecture" width="100%" />
      </a><br /><br />
      <b>Architecture:</b> Satellite-pretrained <b>DINOv3 ViT-L</b> encoder + <b>DPT &amp; FPN</b> decoder.<br /><br />
      <code>Python</code> <code>PyTorch</code> <code>DINOv3</code> <code>Segmentation</code>
      <br /><br />
      <details>
        <summary>Technical details</summary>
        <ul>
          <li>Trained a semantic segmentation model on Pleiades satellite imagery using a satellite-pretrained DINOv3 ViT-L backbone paired with a DPT + FPN decoder.</li>
          <li>Validated with purged spatial cross-validation to prevent geographic leakage and boosted inference with D4 test-time augmentation.</li>
        </ul>
      </details>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <p>
        <img src="https://img.shields.io/badge/4TH%20NATIONAL%20WINNER-Harvard%20HSIL-1E293B?style=for-the-badge&labelColor=4F46E5" alt="4th National Winner - Harvard HSIL Hackathon" />
      </p>
      <b><a href="https://github.com/AthillaZaidan/Cognify">Cognify</a></b> — Privacy-first mobile app detecting ADHD relapse early from passive smartphone metadata signals.<br /><br />
      <a href="./assets/arch/cognify.svg">
        <img src="./assets/arch/cognify.svg" alt="Cognify Architecture" width="100%" />
      </a><br /><br />
      <b>Metrics:</b> <b>0.85 AUC-ROC</b> on OBF-Psychiatric dataset with per-alert SHAP explanations.<br /><br />
      <code>Python</code> <code>scikit-learn</code> <code>Isolation Forest</code> <code>SHAP</code>
      <br /><br />
      <details>
        <summary>Technical details</summary>
        <ul>
          <li>Monitors 5 passive smartphone metadata signals (sleep, app switching, screen time, session fragmentation) to alert both patients and psychologists.</li>
          <li>Trained an Isolation Forest + z-score ensemble with SHAP explanations showing which behavioral signal triggered each alert.</li>
        </ul>
      </details>
    </td>
    <td width="50%" valign="top">
      <p>
        <img src="https://img.shields.io/badge/5TH%20NATIONAL%20WINNER-Hackfest%202026-1E293B?style=for-the-badge&labelColor=7C3AED" alt="5th National Winner - Hackfest 2026" />
      </p>
      <b><a href="https://github.com/AthillaZaidan/Vokara">Vokara</a></b> — Citizen aspiration platform that clusters complaints semantically, prioritizes by region, and drafts policy briefs.<br /><br />
      <a href="./assets/arch/vokara.svg">
        <img src="./assets/arch/vokara.svg" alt="Vokara Architecture" width="100%" />
      </a><br /><br />
      <b>Metrics:</b> <b>85.2% macro F1</b> multi-task IndoBERTweet + automated 7-section policy briefs.<br /><br />
      <code>NLP</code> <code>IndoBERT</code> <code>FastAPI</code> <code>PostgreSQL</code> <code>Qwen 3.5</code>
      <br /><br />
      <details>
        <summary>Technical details</summary>
        <ul>
          <li>Routes citizen reports into operational tickets or strategic issues, clusters similar aspirations via semantic embeddings, and ranks them by regional &amp; population-weighted priority.</li>
          <li>Fine-tuned a multi-task IndoBERTweet model on public complaint + synthetic data for category &amp; Asta Cita classification, paired with a local LLM for 7-section policy briefs.</li>
        </ul>
      </details>
    </td>
  </tr>
</table>

---

## 🛠️ Systems, Agent & Infrastructure Projects

<table>
  <tr>
    <td width="50%" valign="top">
      <sub>🤖 <b>Terminal Coding Agent</b></sub><br />
      <h3><a href="https://github.com/AthillaZaidan/MemoryHarness">MemoryHarness</a></h3>
      Zero-dependency terminal coding agent (<code>mh</code>) that keeps long sessions small and cheap.<br /><br />
      <a href="./assets/arch/memoryharness.svg">
        <img src="./assets/arch/memoryharness.svg" alt="MemoryHarness Architecture" width="100%" />
      </a><br /><br />
      <b>Key Idea:</b> Append-only context tree (<code>branch</code> / <code>fold</code> / <code>discard</code>) preserves prompt cache while offloading &gt;16 KB tool outputs to disk.<br /><br />
      <code>TypeScript</code> <code>CLI</code> <code>Context Engineering</code> <code>Multi-Provider</code>
      <br /><br />
      <details>
        <summary>Highlights</summary>
        <ul>
          <li>Written from scratch in TypeScript with zero runtime dependencies.</li>
          <li>Works across Claude, Gemini/agy, OpenAI-compatible APIs, and Ollama with seamless session portability.</li>
        </ul>
      </details>
    </td>
    <td width="50%" valign="top">
      <sub>🖥️ <b>Self-Hosted Infrastructure</b></sub><br />
      <h3><a href="https://github.com/AthillaZaidan/homelab">homelab</a></h3>
      Self-hosted Ubuntu Server stack running production apps with flat cost and zero vendor lock-in.<br /><br />
      <a href="./assets/arch/homelab.png">
        <img src="./assets/arch/homelab.png" alt="Homelab Architecture" width="100%" />
      </a><br /><br />
      <b>Key Idea:</b> Hardened IaC setup with Cloudflare Tunnel + WAF, Tailscale-only admin bindings, and full observability.<br /><br />
      <code>Docker</code> <code>Terraform</code> <code>Ansible</code> <code>Caddy</code> <code>Prometheus</code> <code>Grafana</code>
      <br /><br />
      <details>
        <summary>Highlights</summary>
        <ul>
          <li>Hosts Fishora (ONNX INT8 + pgvector), Uptime Kuma v2, Dockge, and self-hosted cloud gaming (Wolf/NVENC).</li>
          <li>Observability via Prometheus, Grafana, Loki &amp; Alloy; admin UIs bound strictly to <code>TAILSCALE_IP</code>.</li>
        </ul>
      </details>
    </td>
  </tr>
  <tr>
    <td colspan="2" valign="top">
      <sub>🗄️ <b>PostgreSQL Platform</b></sub><br />
      <h3><a href="https://github.com/AthillaZaidan/datanest">datanest</a></h3>
      PostgreSQL management platform with group-based access control, DB explorer, and versioned schema migrations — Go JSON API + React SPA backed by asynchronous RabbitMQ migration workers.<br /><br />
      <a href="./assets/arch/datanest.svg">
        <img src="./assets/arch/datanest.svg" alt="datanest Architecture" width="100%" />
      </a><br /><br />
      <code>Go</code> <code>TypeScript</code> <code>React</code> <code>PostgreSQL</code> <code>RabbitMQ</code> <code>Docker</code>
      <br /><br />
      <details>
        <summary>Highlights</summary>
        <ul>
          <li>Manages users, groups, grants, connections, and versioned schema migration history across target Postgres instances.</li>
          <li>Decoupled migration execution via RabbitMQ workers with isolated integration testing containers.</li>
        </ul>
      </details>
    </td>
  </tr>
</table>

---

## 🧰 Tech Stack

| Category | Stack |
| :--- | :--- |
| **AI / ML** | <picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=py%2Cpytorch%2Csklearn%2Copencv&theme=dark"><img src="https://skillicons.dev/icons?i=py%2Cpytorch%2Csklearn%2Copencv&theme=light" height="36" alt="AI / ML stack" /></picture> |
| **Backend & Data** | <picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=go%2Cfastapi%2Cnodejs%2Cpostgres%2Crabbitmq%2Cprisma%2Csupabase&theme=dark"><img src="https://skillicons.dev/icons?i=go%2Cfastapi%2Cnodejs%2Cpostgres%2Crabbitmq%2Cprisma%2Csupabase&theme=light" height="36" alt="Backend and Data stack" /></picture> |
| **Frontend** | <picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=ts%2Cjs%2Creact%2Cnextjs%2Cvite%2Ctailwind%2Chtml%2Ccss&theme=dark"><img src="https://skillicons.dev/icons?i=ts%2Cjs%2Creact%2Cnextjs%2Cvite%2Ctailwind%2Chtml%2Ccss&theme=light" height="36" alt="Frontend stack" /></picture> |
| **Infra & Systems** | <picture><source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=aws%2Cdocker%2Cterraform%2Cansible%2Clinux%2Cprometheus%2Cgrafana%2Cgit%2Cgithub&theme=dark"><img src="https://skillicons.dev/icons?i=aws%2Cdocker%2Cterraform%2Cansible%2Clinux%2Cprometheus%2Cgrafana%2Cgit%2Cgithub&theme=light" height="36" alt="Infra and Systems stack" /></picture> <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/opentelemetry/opentelemetry-original.svg" height="36" width="36" alt="OpenTelemetry" /> |
