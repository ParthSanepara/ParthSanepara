<!-- ═══════════════════════ HEADER ═══════════════════════ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=190&section=header&text=Parth%20Sanepara&fontSize=46&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Senior%20Embedded%20Firmware%20Engineer%20%E2%80%A2%20BLE%20%E2%80%A2%20Zephyr%20%E2%80%A2%20IoT%20%E2%80%A2%20EU%20CRA&descAlignY=58&descSize=16" />
</p>

<p align="center">
  <a href="https://github.com/ParthSanepara">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&pause=1000&color=36BCF7&center=true&vCenter=true&width=700&lines=Building+ultra-low-power+connected+devices+%F0%9F%94%8B;Nordic+nRF52+%7C+nRF54+%7C+nRF91+%E2%80%A2+Zephyr+RTOS;BLE+%E2%80%A2+Channel+Sounding+%E2%80%A2+NB-IoT+%2F+LTE-M;Secure-by-design+firmware+for+the+EU+Cyber+Resilience+Act+%F0%9F%9B%A1%EF%B8%8F;Self-hosted+GitHub+Actions+runners+%F0%9F%90%B3;From+schematic+review+to+cloud+%E2%98%81%EF%B8%8F" alt="Typing SVG" />
  </a>
</p>

<p align="center">
  <a href="https://linkedin.com/in/parthsanepara"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
  <a href="https://dev.to/parthsanepara"><img src="https://img.shields.io/badge/dev.to-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" /></a>
  <a href="https://github.com/ParthSanepara?tab=followers"><img src="https://img.shields.io/github/followers/ParthSanepara?style=for-the-badge&logo=github&label=Follow&color=181717" /></a>
  <img src="https://komarev.com/ghpvc/?username=ParthSanepara&style=for-the-badge&color=2c5364&label=Profile+Views" />
</p>

<p align="center">
  <a href="#%EF%B8%8F-eu-cyber-resilience-act-cra"><img src="https://img.shields.io/badge/EU%20CRA-secure--by--design-003399?style=flat-square&logo=europeanunion&logoColor=FFCC00" /></a>
  <img src="https://img.shields.io/badge/Zephyr-contributor-7929D2?style=flat-square&logo=zephyrproject&logoColor=white" />
  <a href="https://hub.docker.com/r/parthsanepara/github-action-runner"><img src="https://img.shields.io/docker/pulls/parthsanepara/github-action-runner?style=flat-square&logo=docker&logoColor=white&label=runner%20pulls&color=2496ED" /></a>
  <a href="https://chromewebstore.google.com/detail/gitsync/bnojofeconokhnddefoabfhabgdlmhkj"><img src="https://img.shields.io/chrome-web-store/users/bnojofeconokhnddefoabfhabgdlmhkj?style=flat-square&logo=googlechrome&logoColor=white&label=GitSync%20users&color=34A853" /></a>
</p>

---

### 👨‍💻 About Me

```c
typedef struct {
    const char *name;
    const char *role;
    const char *location;
    uint8_t     years_experience;
    const char *focus[4];
    const char *motto;
} engineer_t;

static const engineer_t parth = {
    .name             = "Parth Sanepara",
    .role             = "Senior Embedded Firmware Engineer",
    .location         = "Bengaluru, India 🇮🇳",
    .years_experience = 7,
    .focus            = { "BLE & Channel Sounding", "Zephyr RTOS",
                          "Cellular IoT (NB-IoT/LTE-M)", "Ultra-low-power design", "Wearable Tech", "Industrial IoT" },
    .motto            = "Every microamp counts. ⚡",
};
```

- 🏢 Senior Embedded Firmware Engineer at **Thingularity Consulting**
- 🔬 I take devices from **schematic review → board bring-up → firmware → cloud** (AWS IoT Core)
- 🧩 Independent consultant for **BLE code reviews** and **nRF feasibility assessments**
- 🌱 Building an open **IoT platform (HPRS)** and developer tools on the side — latest: **[github-action-runner](https://github.com/ParthSanepara/github-action-runner)** and **[GitSync](https://chromewebstore.google.com/detail/gitsync/bnojofeconokhnddefoabfhabgdlmhkj)**
- 🛡️ Implementing the **EU Cyber Resilience Act (CRA)** on my own products — secure-by-design firmware, SBOMs and vulnerability handling ([details ↓](#%EF%B8%8F-eu-cyber-resilience-act-cra))
- 💬 Ask me about **Zephyr, nRF Connect SDK, BLE power optimization, and battery-life budgeting**

---

### 🔥 Currently Building (Open Source)

<table>
<tr>
<td width="50%" valign="top">

#### 🐳 [github-action-runner](https://github.com/ParthSanepara/github-action-runner) — `v1.0.0-rc1`
Self-hosted **GitHub Actions runner** in a Docker image. Ephemeral by default: one job, then a clean re-register. Multi-arch (`amd64` / `arm64`), published to **Docker Hub** and **GHCR**.

- 🔐 PAT **or GitHub App** auth, token kept out of the job environment
- 🐋 Docker socket **or Docker-in-Docker** sidecar mode
- 🏢 GitHub.com, **GitHub Enterprise Server** and GHE.com
- 📦 `slim` and `full` variants · automated runner bumps · hardened release pipeline

<a href="https://hub.docker.com/r/parthsanepara/github-action-runner"><img src="https://img.shields.io/docker/pulls/parthsanepara/github-action-runner?style=flat-square&logo=docker&logoColor=white&color=2496ED" /></a>
<a href="https://hub.docker.com/r/parthsanepara/github-action-runner/tags"><img src="https://img.shields.io/docker/v/parthsanepara/github-action-runner?sort=semver&style=flat-square&label=version" /></a>
<a href="https://hub.docker.com/r/parthsanepara/github-action-runner"><img src="https://img.shields.io/docker/image-size/parthsanepara/github-action-runner/latest?style=flat-square&label=size" /></a>
<a href="https://github.com/ParthSanepara/github-action-runner/pkgs/container/github-action-runner"><img src="https://img.shields.io/badge/ghcr.io-available-181717?style=flat-square&logo=github" /></a>

```bash
docker run -d --restart=always \
  -e GITHUB_PAT=ghp_xxx -e GITHUB_REPOSITORY=owner/repo \
  parthsanepara/github-action-runner:latest
```

`Docker` `GitHub Actions` `Shell` `CI/CD` `Supply-chain security`

</td>
<td width="50%" valign="top">

#### 🏷️ [PSLabel](https://github.com/hprs-in/PSLabel) — full-stack ESL, end to end
The Electronic Shelf Label platform is growing into a complete stack, built in the open as it matures:

- 🔩 **Firmware** — nRF54L + Zephyr, BLE ESL profile, e-paper driving
- 🏭 **Production** — SoC-aware provisioning with OTP-backed device identity on **nRF54L10**
- 📱 **Mobile app** — Flutter, **v0.1.0 shipped**: BLE transport with contract tests, ESL protocol codec checked against firmware-generated vectors, simulated tags, diagnostics
- 🖥️ **Gateway** — [gateway UI](https://github.com/pslabel/pslabel-gateway-ui), [BLE agent](https://github.com/pslabel/pslabel-ble-agent) and [IoT agent](https://github.com/pslabel/pslabel-iot-agent)
- 🛡️ Designed against **EU CRA** Annex I from day one

`nRF54L` `Zephyr` `BLE ESL` `Flutter` `e-Paper` `Edge → Cloud`

</td>
</tr>
</table>

<details>
<summary><b>📅 Recent milestones</b></summary>
<br/>

| When | What |
|---|---|
| Dec 2026 | 🐳 **github-action-runner v1.0.0-rc1**: GitHub App auth, DinD mode, GHES support, slim/full images |
| Dec 2026 | 📱 **PSLabel mobile v0.1.0**: Flutter app with BLE ESL codec and tag simulator |
| Dec 2026 | 🏭 **PSLabel production**: nRF54L10 provisioning with OTP identity (in progress) |
| Sep 2026 | 🔁 **GitSync** launched on Product Hunt and the Chrome Web Store |
| Sep 2026 | 🛡️ Started a structured **EU CRA** implementation program on my own products |

</details>

<p align="center">
  <a href="https://github.com/ParthSanepara/github-action-runner"><img src="https://github-readme-stats.vercel.app/api/pin/?username=ParthSanepara&repo=github-action-runner&theme=tokyonight&hide_border=true&border_radius=10" /></a>
  <a href="https://github.com/ParthSanepara/GitSync"><img src="https://github-readme-stats.vercel.app/api/pin/?username=ParthSanepara&repo=GitSync&theme=tokyonight&hide_border=true&border_radius=10" /></a>
</p>

---

### 🚀 Featured Projects

<table>
<tr>
<td width="50%" valign="top">

#### 🏷️ [PSLabel](https://github.com/hprs-in/PSLabel)
Open-source **Electronic Shelf Label (ESL)** platform — BLE e-paper tags built for years of battery life.

`nRF54L` `Zephyr` `BLE ESL` `e-Paper` `NFC (planned)`

</td>
<td width="50%" valign="top">

#### 📡 [MQTTLab](https://mqttlab.com)
Developer-first **managed MQTT broker** and testing toolkit for IoT developers — explore topics, inspect messages, load-test devices.

`MQTT` `Next.js` `SaaS` `IoT DevTools`

</td>
</tr>
<tr>
<td width="50%" valign="top">

#### 🌐 [HPRS](https://hprs.in)
Multi-tenant **IoT platform** connecting low-power devices to the cloud, with vertical products (PSLabel is the first).

`IoT Platform` `Multi-tenant` `Edge → Cloud`

</td>
<td width="50%" valign="top">

#### 🔁 [GitSync](https://chromewebstore.google.com/detail/gitsync/bnojofeconokhnddefoabfhabgdlmhkj) — 🚀 *Live on Product Hunt*
Chrome extension to **sync branches between GitHub repositories** without leaving the browser — full history or latest commit only, into an existing or new branch. Sign-in via GitHub OAuth device flow; git runs over HTTPS straight from the browser, **no GitSync server in the path**.

<a href="https://www.producthunt.com/products/gitsync/reviews/new?utm_source=badge-product_review&utm_medium=badge&utm_source=badge-gitsync" target="_blank"><img src="https://api.producthunt.com/widgets/embed-image/v1/product_review.svg?product_id=1332709&theme=neutral" alt="GitSync - Sync&#0032;branches&#0032;between&#0032;GitHub&#0032;repos&#0044;&#0032;right&#0032;from&#0032;Chrome | Product Hunt" style="width: 250px; height: 54px;" width="250" height="54" /></a>
<a href="https://www.producthunt.com/products/gitsync?embed=true&amp;utm_source=badge-featured&amp;utm_medium=badge&amp;utm_campaign=badge-gitsync" target="_blank" rel="noopener noreferrer"><img alt="GitSync - Sync branches between GitHub repos, right from Chrome | Product Hunt" width="250" height="54" src="https://api.producthunt.com/widgets/embed-image/v1/featured.svg?post_id=1267063&amp;theme=light&amp;t=1791224339707"></a>

⭐ **Tried GitSync?** [Leave a quick review on Product Hunt](https://www.producthunt.com/products/gitsync/reviews/new) — it really helps an indie launch.

<a href="https://chromewebstore.google.com/detail/gitsync/bnojofeconokhnddefoabfhabgdlmhkj"><img src="https://img.shields.io/chrome-web-store/v/bnojofeconokhnddefoabfhabgdlmhkj?style=flat-square&logo=googlechrome&logoColor=white&label=Chrome%20Web%20Store&color=4285F4" alt="GitSync on the Chrome Web Store" /></a>
<a href="https://chromewebstore.google.com/detail/gitsync/bnojofeconokhnddefoabfhabgdlmhkj"><img src="https://img.shields.io/chrome-web-store/users/bnojofeconokhnddefoabfhabgdlmhkj?style=flat-square&logo=googlechrome&logoColor=white&label=users&color=34A853" alt="GitSync users" /></a>
<a href="https://github.com/ParthSanepara/GitSync/issues"><img src="https://img.shields.io/badge/Issues%20%26%20feedback-public%20repo-181717?style=flat-square&logo=github" /></a>

`Chrome Extension` `GitHub API` `OAuth Device Flow` `JavaScript`

</td>
</tr>
</table>

---

### 🛡️ EU Cyber Resilience Act (CRA)

> Regulation (EU) 2024/2847: every product with digital elements sold in the EU must be **secure by design** and **supported with security updates** for its whole life. I'm putting it into practice on my own devices first.

| Date | Milestone | Status |
|---|---|---|
| **11 Sep 2026** | Art. 14 reporting of actively exploited vulnerabilities and incidents (24 h / 72 h / 14 days) | 🟢 In force |
| **31 Dec 2026** | Product-specific harmonised standards expected | 🟡 Pending |
| **11 Dec 2027** | Annex I requirements, CE marking and technical documentation fully apply | 🔵 Upcoming |

**What I'm building into nRF / Zephyr products (PSLabel, HPRS):**

- 🔑 **Secure boot and signed OTA updates** (MCUboot), with anti-rollback protection
- 📦 **SBOMs** generated in CI for firmware and companion apps
- 🧭 **Threat modelling** and Annex I requirement → control → evidence traceability
- 📣 **Coordinated vulnerability disclosure**: CVD policy, `security.txt`, Art. 14 reporting runbook
- 📁 **Technical documentation** drafted in Annex VII format

🧪 **Shipping a connected device into the EU?** I offer **CRA gap assessments** for embedded / IoT products. Reach out on [LinkedIn](https://linkedin.com/in/parthsanepara).

---

### 🛠️ Tech Stack
 
<h4 align="center">Languages</h4>
<h4 align="center">
<img src="https://readme-components.vercel.app/api?component=logo&logo=c&text=false&animation=spin&fill=black&textfill=bface6&">
<img src="https://readme-components.vercel.app/api?component=logo&logo=cplusplus&text=false&animation=spin&fill=black&textfill=bface6&">
<img src="https://readme-components.vercel.app/api?component=logo&logo=rust&text=false&animation=spin&fill=black&textfill=bface6&">
<img src="https://readme-components.vercel.app/api?component=logo&logo=python&text=false&animation=spin&fill=black&textfill=bface6&">
<img src="https://readme-components.vercel.app/api?component=logo&logo=gnubash&text=false&animation=spin&fill=black&textfill=bface6&">
</h4>
 
<h4 align="center">Tech &amp; Tools</h4>
<h4 align="center">
<img src="https://readme-components.vercel.app/api?component=logo&logo=linux&text=false&animation=spin&fill=black&textfill=bface6&">
<img src="https://readme-components.vercel.app/api?component=logo&logo=ubuntu&text=false&animation=spin&fill=black&textfill=bface6&">
<img src="https://readme-components.vercel.app/api?component=logo&logo=raspberrypi&text=false&animation=spin&fill=black&textfill=bface6&">
<img src="https://readme-components.vercel.app/api?component=logo&logo=bluetooth&text=false&animation=spin&fill=black&textfill=bface6&">
<img src="https://readme-components.vercel.app/api?component=logo&logo=zigbee&text=false&animation=spin&fill=black&textfill=bface6&">
<img src="https://readme-components.vercel.app/api?component=logo&logo=nfc&text=false&animation=spin&fill=black&textfill=bface6&">
<img src="https://readme-components.vercel.app/api?component=logo&logo=amazonaws&text=false&animation=spin&fill=black&textfill=bface6&">
</h4>
<h4 align="center">
<img src="https://readme-components.vercel.app/api?component=logo&logo=git&text=false&animation=spin&fill=black&textfill=bface6&">
<img src="https://readme-components.vercel.app/api?component=logo&logo=github&text=false&animation=spin&fill=black&textfill=bface6&">
<img src="https://readme-components.vercel.app/api?component=logo&logo=githubactions&text=false&animation=spin&fill=black&textfill=bface6&">
<img src="https://readme-components.vercel.app/api?component=logo&logo=jira&text=false&animation=spin&fill=black&textfill=bface6&">
<img src="https://readme-components.vercel.app/api?component=logo&logo=cmake&text=false&animation=spin&fill=black&textfill=bface6&">
<img src="https://readme-components.vercel.app/api?component=logo&logo=docker&text=false&animation=spin&fill=black&textfill=bface6&">
<img src="https://readme-components.vercel.app/api?component=logo&logo=neovim&text=false&animation=spin&fill=black&textfill=bface6&">
<img src="https://readme-components.vercel.app/api?component=logo&logo=visualstudiocode&text=false&animation=spin&fill=black&textfill=bface6&">
</h4>
 
<p align="center"><sub><b>Silicon &amp; RTOS</b> — Nordic nRF52 / nRF54 / nRF91 • Zephyr RTOS • nRF Connect SDK • ESP32 • STM32 • ARM Cortex-M<br/><b>Connectivity</b> — BLE • Channel Sounding • Wi-Fi • Zigbee • NFC • NB-IoT / LTE-M • LoRaWAN • MQTT • AWS IoT Core<br/><b>Bench</b> — Power Profiler Kit II • current profiling • logic analyzer • J-Link / SWD • nRF Sniffer</sub></p>

---

### 🏅 Certifications & Education

- 🐧 **Linux Foundation** — Zephyr Technical Contributor
- 🔵 **Nordic Semiconductor** — multiple Nordic Developer Academy certifications
- 🎓 **PG Diploma, Embedded Systems** — CDAC
- 🎓 **B.E., Power Electronics Engineering** — GTU

---

### 🧠 Currently Exploring

| Area | What I'm digging into |
|---|---|
| 🛡️ **Product security standards** | EN 18031, ETSI EN 303 645 and IEC 62443-4-2 — how they map onto CRA Annex I |
| 📏 **BLE Channel Sounding & UWB** | High-accuracy distance measurement for tags and trackers |
| 📡 **LPWAN** | NB-IoT, LTE-M, LoRaWAN — power profiles and coverage trade-offs |
| 🛰️ **NTN** | Non-Terrestrial Networks for satellite IoT |
| 🤖 **Edge AI** | On-device inference and RAG-assisted diagnostics for embedded systems |
| ⌚ **Wearables** | Health/fitness devices on tiny batteries (rings, charms, bands) |

---

### 🤝 Let's Collaborate

- 🔋 Ultra-low-power embedded designs and battery-life optimization
- 🌐 Open-source hardware/firmware for connected devices
- 📡 Satellite-enabled and cellular IoT solutions
- 🧪 **Need a BLE firmware review, nRF feasibility check or CRA gap assessment?** Reach out on [LinkedIn](https://linkedin.com/in/parthsanepara).
- 🐳 **Running self-hosted CI?** Try [github-action-runner](https://github.com/ParthSanepara/github-action-runner). Issues and PRs welcome.
- ⭐ **Using GitSync?** I'd love your feedback — [write a review on Product Hunt](https://www.producthunt.com/products/gitsync/reviews/new) or [open an issue](https://github.com/ParthSanepara/GitSync/issues).

---

### 📊 GitHub Stats

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=ParthSanepara&show_icons=true&include_all_commits=true&count_private=true&theme=tokyonight&hide_border=true&border_radius=10" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=ParthSanepara&layout=compact&langs_count=8&theme=tokyonight&hide_border=true&border_radius=10" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=ParthSanepara&theme=tokyonight&hide_border=true&border_radius=10&date_format=M%20j%5B%2C%20Y%5D" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ParthSanepara/ParthSanepara/output/github-snake-dark.svg" />
    <img alt="Contribution snake" src="https://raw.githubusercontent.com/ParthSanepara/ParthSanepara/output/github-snake.svg" />
  </picture>
</p>

---

### ⚡ Recent Activity

<!--START_SECTION:activity-->
1. 🎉 Merged PR [#61](https://github.com/ParthSanepara/github-action-runner/pull/61) in [ParthSanepara/github-action-runner](https://github.com/ParthSanepara/github-action-runner)
2. 💪 Opened PR [#61](https://github.com/ParthSanepara/github-action-runner/pull/61) in [ParthSanepara/github-action-runner](https://github.com/ParthSanepara/github-action-runner)
3. 🗣 Commented on [#38](https://github.com/ParthSanepara/github-action-runner/issues/38#issuecomment-7699261412) in [ParthSanepara/github-action-runner](https://github.com/ParthSanepara/github-action-runner)
4. 🎉 Merged PR [#60](https://github.com/ParthSanepara/github-action-runner/pull/60) in [ParthSanepara/github-action-runner](https://github.com/ParthSanepara/github-action-runner)
5. 💪 Opened PR [#60](https://github.com/ParthSanepara/github-action-runner/pull/60) in [ParthSanepara/github-action-runner](https://github.com/ParthSanepara/github-action-runner)
6. 🎉 Merged PR [#59](https://github.com/ParthSanepara/github-action-runner/pull/59) in [ParthSanepara/github-action-runner](https://github.com/ParthSanepara/github-action-runner)
<!--END_SECTION:activity-->

<!-- ═══════════════════════ FOOTER ═══════════════════════ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=110&section=footer" />
</p>

<p align="center"><i>⚡ Designing devices that sip power and speak to the cloud.</i></p>