<div align="center">

# Hi there, I'm Asaf Lecht | אסף לכט

### Full-Stack AI/Data Engineer | Automation Specialist

<!-- Typing SVG: dynamic text effect -->
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&pause=1000&color=2196F3&center=true&vCenter=true&width=650&lines=Building+Production-Ready+AI;Bridging+Legacy+Data+with+Modern+Tech;Automating+Workflows+with+LLMs" alt="Typing SVG" />
</a>

<br/>

<!-- Social Badges -->
<a href="https://seithx.github.io">
  <img src="https://img.shields.io/badge/Blog-222222?style=for-the-badge&logo=githubpages&logoColor=white" />
</a>
<a href="https://www.linkedin.com/in/asaflecht">
  <img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" />
</a>
<a href="mailto:asaflecht@gmail.com">
  <img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" />
</a>
<a href="https://github.com/Seithx">
  <img src="https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white" />
</a>

</div>

<br/>

## About Me

```python
class Engineer:
    def __init__(self):
        self.name = "Asaf Lecht"  # אסף לכט
        self.role = "Full-Stack AI/Data Engineer"
        self.location = "Israel"
        self.stack = ["Python", "JavaScript", "Claude Code", "Gemini",
                      "Playwright", "FastAPI", "Docker", "Google Cloud"]

    def mission(self):
        return "Bridging legacy enterprise data with modern AI architectures."
```

I build production-ready systems that replace manual workflows with AI-powered automation. My work spans manufacturing video analysis, document processing pipelines, RAG knowledge bases, and browser automation. I write about the process -- struggles, breakthroughs, and lessons -- on [my blog](https://seithx.github.io). I also built [Smart Hebrew RTL](https://chromewebstore.google.com/detail/mceaejlgpljlmfmejpgfjmpolkehippf), a Chrome extension with 80+ users for fixing Hebrew typing in AI chats.

---

## Technical Stack

<div align="center">

| **Languages** | **AI & Data** | **Frameworks** | **DevOps & Tools** |
| :---: | :---: | :---: | :---: |
| ![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white) <br> ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black) <br> ![Apps Script](https://img.shields.io/badge/Apps_Script-4285F4?style=flat&logo=google&logoColor=white) <br> ![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=flat&logo=powershell&logoColor=white) | ![Claude Code](https://img.shields.io/badge/Claude_Code-D97757?style=flat&logo=anthropic&logoColor=white) <br> ![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat&logo=google&logoColor=white) <br> ![ChromaDB](https://img.shields.io/badge/ChromaDB-fe5c00?style=flat) <br> ![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white) <br> ![FFmpeg](https://img.shields.io/badge/FFmpeg-007808?style=flat&logo=ffmpeg&logoColor=white) | ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white) <br> ![Flask](https://img.shields.io/badge/Flask-000000?style=flat&logo=flask&logoColor=white) <br> ![React](https://img.shields.io/badge/React-20232A?style=flat&logo=react&logoColor=61DAFB) <br> ![Electron](https://img.shields.io/badge/Electron-47848F?style=flat&logo=electron&logoColor=white) <br> ![PyQt6](https://img.shields.io/badge/PyQt6-41CD52?style=flat&logo=qt&logoColor=white) | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white) <br> ![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logo=playwright&logoColor=white) <br> ![GitHub Actions](https://img.shields.io/badge/Actions-2088FF?style=flat&logo=github-actions&logoColor=white) <br> ![GCP](https://img.shields.io/badge/Cloud_Run-4285F4?style=flat&logo=google-cloud&logoColor=white) |

</div>

---

## Standout Projects

### [Smart Hebrew RTL](https://chromewebstore.google.com/detail/mceaejlgpljlmfmejpgfjmpolkehippf)
> **Chrome Extension -- 80+ Active Users**

*   **The Tech:** JavaScript, Chrome Extensions API, CSS injection.
*   **The Solution:** Fixes Hebrew RTL text direction across AI chat interfaces, social media, and forums. Published on the Chrome Web Store ([landing page](https://github.com/Seithx/smarthebrewrtl-extension-landing)).

### [WordPress to RAG Pipeline](https://github.com/Seithx/wordpress-to-rag-pipeline)
> **Production ETL: 20K+ WordPress Pages to LLM-Ready Markdown**

*   **The Tech:** Python, BeautifulSoup, FastAPI, multiprocessing, WP REST API, Gemini API.
*   **The Solution:** End-to-end pipeline that extracts WordPress content, strips 88% boilerplate, deduplicates via content hashing (caught 1,900+ dupes), preserves threaded comments, and bundles 18.5M words into RAG-ready sources. Incremental updates via REST API polling. Open source.

### Personal Information Hub
> **24/7 Messaging Monitor with AI Digests**

*   **The Tech:** Python, Docker, IMAP, Gemini, healthchecks.io, PowerShell.
*   **The Solution:** Monitors dozens of messaging groups and email newsletters and sends a daily AI digest. Self-hosted on a home server with watchdogs, dead-man switches, OS-keychain secrets and automated crash recovery.

### Browser Automation API Wrapper
> **REST API for Web Apps Without APIs**

*   **The Tech:** Python, FastAPI, Playwright, headless Chromium.
*   **The Solution:** Wraps web applications that lack public APIs with clean REST endpoints. Persistent browser session handles auth natively. 24h endurance tested with heartbeat monitoring.

### AI Invoice Processing
> **Automated Document Extraction into ERP**

*   **The Tech:** Google Apps Script, Gemini, HTML/JS dashboard.
*   **The Solution:** PDFs arrive via email or cloud storage, AI extracts structured data, and exports in the ERP's import format. Hebrew web dashboard for review and approval.

### Hebrew News Extractor
> **Article Extraction Service for 17 Israeli News Sites**

*   **The Tech:** Python, Docker, Google Cloud Run.
*   **The Solution:** A web service that extracts clean article text from Israeli news outlets. Per-site extraction strategies with fallback chains, deployed as a lightweight API.

---

## Recent Blog Posts

<!-- BLOG-POST-LIST:START -->
- [Hardening my home server so it stops waking me up](https://seithx.github.io/2026/12/08/hardening-my-home-server-so-it-stops-waking-me-up.html)
- [Hardening my home server: Windows keychain, Gemini fallbacks, and glibc traps](https://seithx.github.io/2026/12/08/hardening-my-home-server-windows-keychain-gemini-fallbacks-and-glibc-traps.html)
- [Catching silent failures with dead-man switches and Healthchecks.io](https://seithx.github.io/2026/12/04/catching-silent-failures-with-dead-man-switches-and-healthchecks-io.html)
- [GPU sleep hacks, transcript guardrails, and benchmark traps](https://seithx.github.io/2026/12/04/gpu-sleep-hacks-transcript-guardrails-and-benchmark-traps.html)
- [From WhatsApp to Telegram: Proxying, privacy, and pushing the limits](https://seithx.github.io/2026/07/28/from-whatsapp-to-telegram-proxying-privacy-and-pushing-the-limits.html)
<!-- BLOG-POST-LIST:END -->

[Read more on my blog...](https://seithx.github.io)
