  <div align="center">

# SYED RAYYAN

**Computer Science & Engineering · Software Development · Open Source**

I build practical software, solve engineering problems, and contribute to projects used by other developers.

[Portfolio](https://www.syedrayyan.tech/) · [LinkedIn](https://www.linkedin.com/in/syed-ryaaan-5bb313384/) · [GitHub](https://github.com/syedryaaan) · [LeetCode](https://leetcode.com/u/SYEDRAYYAN_1122/) · [CodeChef](https://www.codechef.com/users/syed_ryaaan) · [Codeforces](https://codeforces.com/profile/syedryaaan)

</div>

---

## About

I'm a B.Tech Computer Science & Engineering student at **Mirai School of Technology**, interested in software engineering, backend systems, and problem solving.

I enjoy working across the development cycle: understanding a problem, exploring an existing codebase, implementing a focused solution, writing regression tests, and incorporating review feedback.

**Current engineering interests**

- Full-stack development and backend engineering.
- Data structures, algorithms, and competitive programming.
- Open-source contributions and collaborative software development.
- Accessibility engineering and frontend quality.
- AI-powered applications and practical automation.

## Featured project

<div align="center">

### [MandiMitra AI — Your Voice-Powered Mandi Companion](https://github.com/syedryaaan/mitra)

**Speak naturally. Understand clearly. Track every rupee.**

A multilingual application designed to help small and marginal farmers in India record and understand mandi crop sales through natural voice conversations in **Hindi, Telugu, and English**.

[**Explore the source code →**](https://github.com/syedryaaan/mitra) · [**Open live application →**](https://mitra-weld.vercel.app/dashboard)

</div>

### The problem

Recording crop sales, deductions, and payments can be difficult when transaction interfaces rely heavily on typing and complex forms.

MandiMitra explores a voice-first approach to make these records easier to create, understand, and manage.

### What it does

| Capability | Implementation |
|---|---|
| Multilingual experience | Hindi, Telugu, English and mixed-language input |
| Voice transaction recording | Crop, quantity, selling price, deductions and payment details |
| Voice interaction | Speech recognition and spoken confirmation |
| Transaction management | Search, filtering, editing and printable receipts |
| Financial dashboard | Sales, net earnings, deductions and pending payments |
| Data persistence | Express APIs with MongoDB/Mongoose and local fallbacks |
| Voice assistance | Multilingual parsing with optional AI extraction integrations |

### Architecture

```mermaid
flowchart TD
    A["Farmer"] --> B["React + Vite Application"]
    B --> C["Voice Recognition"]
    C --> D["Voice Controller & Parser"]
    D --> E["Transaction Workflow"]
    B --> F["Express REST API"]
    F --> G["Voice Extraction Service"]
    G --> H["AI Integration / NLP Fallback"]
    F --> I["MongoDB + Mongoose"]
    F -.-> J["Local JSON Fallback"]
    B -.-> K["Browser Local Storage"]
    I --> L["Dashboard & Analytics"]
    E --> F
```

### Technology

**Frontend:** React 18 · Vite · Tailwind CSS · React Router · Recharts

**Backend:** Node.js · Express.js · Mongoose · MongoDB

**Voice and language:** Web Speech API · Speech Recognition · Speech Synthesis · Multilingual NLP

**AI integrations:** Optional Gemini and OpenAI integrations.

The project also includes local fallback mechanisms for situations where configured services are unavailable.

---

## Open-source contributions

I contribute to established codebases by investigating issues, implementing focused fixes, adding regression tests, and incorporating maintainer feedback.

My work includes accessibility, UI improvements, backend reliability, documentation, and test coverage.

### Meshery

<text color="secondary" size="sm">Accessibility · Documentation · UI · Regression testing</text>

| Pull request | Engineering contribution |
|---|---|
| [#26592](https://github.com/meshery/meshery/pull/26592) | Synchronised the dark-mode toggle's `aria-pressed` state with the active theme. |
| [#26325](https://github.com/meshery/meshery/pull/26325) | Kept the sidebar's `aria-expanded` state synchronized with its visibility. |
| [#26320](https://github.com/meshery/meshery/pull/26320) | Added screen-reader announcements for documentation search results. |
| [#26328](https://github.com/meshery/meshery/pull/26328) | Added a skip link for keyboard users to bypass repeated navigation. |
| [#26245](https://github.com/meshery/meshery/pull/26245) | Added unique IDs and accessible names to connection-status controls. |
| [#26401](https://github.com/meshery/meshery/pull/26401) | Connected Playwright and mesheryctl test results from testing guides. |
| [#26357](https://github.com/meshery/meshery/pull/26357) | Improved rendering of synced permission keys in documentation. |
| [#26349](https://github.com/meshery/meshery/pull/26349) | Improved per-item field documentation in the validation API reference. |

### OpenTelemetry Collector Contrib

<text color="secondary" size="sm">Go · Concurrency · Automated testing</text>

**[PR #54108 — Test concurrent namespace watcher restarts](https://github.com/open-telemetry/opentelemetry-collector-contrib/pull/54108)**

Added test coverage for independent namespace watcher recovery when multiple watches expire, verifying that each restart uses its own resource version without changing the shared version.

### freeCodeCamp

<text color="secondary" size="sm">JavaScript · Curriculum correctness · Regression testing</text>

**[PR #71859 — Handle undefined rooms in campus directory](https://github.com/freeCodeCamp/freeCodeCamp/pull/71859)**

Fixed handling of `null`, `undefined`, and missing room values and added regression coverage for these cases.

### Taskuary

<text color="secondary" size="sm">Accessibility · Documentation</text>

- [PR #184](https://github.com/ldbumble/taskuary/pull/184) — Made a disclosure control keyboard accessible.
- [PR #187](https://github.com/ldbumble/taskuary/pull/187) — Corrected settings references in the documentation.

<div align="center">

[**Explore all my pull requests →**](https://github.com/syedryaaan?tab=pullrequests)

</div>

## Selected repositories

A few additional areas of my development work:

| Repository | Focus |
|---|---|
| [weather](https://github.com/syedryaaan/weather) | JavaScript and API-based web development |
| [data_science](https://github.com/syedryaaan/data_science) | Python and exploratory data analysis |
| [web-dev](https://github.com/syedryaaan/web-dev) | Web development and EJS |
| [dsa-cpp](https://github.com/syedryaaan/dsa-cpp) | C++ and algorithmic problem solving |

[Browse all repositories →](https://github.com/syedryaaan?tab=repositories)

## Technical toolkit

| Category | Technologies |
|---|---|
| Languages | C++, Python, JavaScript, SQL |
| Frontend | React, Vite, HTML5, CSS3, Tailwind CSS |
| Backend | Node.js, Express.js, REST APIs |
| Databases | MongoDB, Mongoose, MySQL |
| Data analysis | Pandas, NumPy, Matplotlib, Seaborn |
| Development tools | Git, GitHub, VS Code, Figma |

## Competitive programming

I practise competitive programming to strengthen algorithmic thinking, data-structure selection, time and space complexity analysis, and implementation under constraints.

<div align="center">

[**LeetCode**](https://leetcode.com/u/SYEDRAYYAN_1122/) &nbsp; · &nbsp;
[**CodeChef**](https://www.codechef.com/users/syed_ryaaan) &nbsp; · &nbsp;
[**Codeforces**](https://codeforces.com/profile/syedryaaan)

</div>

## Connect

<div align="center">

**Let's build something meaningful.**

[Portfolio](https://www.syedrayyan.tech/) · [LinkedIn](https://www.linkedin.com/in/syed-ryaaan-5bb313384/) · [GitHub](https://github.com/syedryaaan)

</div>

---

<div align="center">

*Build with curiosity. Contribute with care. Improve with every review.*

</div>
