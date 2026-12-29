<div align="center">
  <img src="https://avatars.githubusercontent.com/u/375125316?s=200&v=4" alt="Ferris Accessibility logo" width="96" />
  <h1>Ferris Accessibility (FerrisA11y)</h1>
  <p>
    <strong>An accessibility platform revolutionising websites with optional, private AI.</strong>
  </p>
  <p>
    <a href="https://github.com/Ferrisa11y/ferris">Chrome Extension</a> ·
    <a href="https://github.com/Ferrisa11y/ferris.js">ferris.js</a> ·
    <a href="https://github.com/Ferrisa11y/ferris-learn">Ferris Learn</a>
  </p>
</div>

---

## Why Ferris?

The web isn't built for every brain. **Ferris** started with *Ferris Learn* (an accessible way to learn Rust with switchable modes) and grew into a free, open ecosystem for the whole web.

Most of Ferris works with **zero AI** using ordinary HTML, CSS, and JavaScript. When you *do* want AI (to shorten dense text or fix broken page styles), it is **optional, local-first, and privacy-focused**.

---

## Repositories

| Repository | What it is |
| :--- | :--- |
| **[`ferris`](https://github.com/Ferrisa11y/ferris)** | The **Ferris Chrome extension**. Brings presets, OpenDyslexic & Atkinson Hyperlegible fonts, colour overlays, reading ruler, sprint timer, and optional AI tools to any website. |
| **[`ferris.js`](https://github.com/Ferrisa11y/ferris.js)** | A free, drop-in script that gives any website the same accessibility controls—plus HTML attributes so site owners can set up their own steps, short text, and focus views. |
| **[`ferris-learn`](https://github.com/Ferrisa11y/ferris-learn)** | The accessible Rust learning site where Ferris started. Features 45 base lessons, coding challenges, and 5 goal paths (CLI, Tauri, OS dev, web backend, Bevy). |

---

## Quick Start for Website Owners

Add one line before `</body>` to give visitors the Ferris accessibility panel—no setup required:
```
<script src="https://ferrisa11y.github.io/ferris.js/ferris.js"></script>
```
---

## Licensing

Everything in **FerrisA11y**—including `ferris`, `ferris.js`, `ferris-learn`, documentation, and org configs—is licensed under the **[GNU General Public License v3.0 (GPLv3)](https://www.gnu.org/licenses/gpl-3.0.html)**. Any modified versions or derivative works distributed to others must also be released under GPLv3 with source code made available.

<br><br>
### Notes
<details>
  <summary>AI Usage &amp; Disclosure</summary>

  **FerrisA11y** uses AI selectively, with human review and privacy guardrails in place:

  - **Code generation:** Parts of the codebase and initial drafts were generated with AI assistance (including Claude) and reviewed by humans before publishing.
  - **Ferris Chrome extension (on-demand only):** Optional AI assists with **Shorten text** (up to 15 paragraphs or selected text, with a one-click restore) and **Fix with AI** (inspecting HTML tag and class names—not page text—to help adapt overridden styles).
  - **Local-first privacy order:** Tries Chrome's built-in AI (Gemini Nano) locally, then Ollama locally, with Groq as an optional, off-by-default cloud fallback that requires explicit confirmation and avoids password fields.
  - **Non-AI core:** Most accessibility controls—fonts, spacing, overlays, reading ruler, presets, and `ferris.js` site-authored short text—work with zero AI.

</details>

<details>
  <summary>Licence (GNU GPLv3)</summary>

  **Everything in FerrisA11y is licensed under GNU GPLv3.**

  - **Scope:** Applies to all repositories, scripts, extensions, lessons, and documentation under `Ferrisa11y` (`ferris`, `ferris.js`, `ferris-learn`, and `.github`).
  - **Copyleft requirement:** If you distribute modified or combined works, you must license them under GPLv3 and provide corresponding source code.
  - **Full text:** See the repository `LICENSE` file or the [GNU GPLv3 text](https://www.gnu.org/licenses/gpl-3.0.html).

</details>

<details>
  <summary>Privacy Policy</summary>

  **Last updated:** `29-12-2026`  
  **Project:** Ferris Accessibility (`Ferrisa11y`) — including the Ferris Chrome extension (`ferris`), `ferris.js`, and Ferris Learn (`ferris-learn`).

  ### 1. The Short Version
  - **No account or tracking required.** Your accessibility settings and learning progress stay in your browser by default.
  - **Local-first AI.** Most features use zero AI. When AI is used, it prefers local models first.
  - **Optional cloud fallback only with consent.** Groq is off by default, requires your own API key and confirmation, and is skipped on pages with password fields.

  ### 2. Data Stored Locally on Your Device
  - **Ferris Learn:** Lesson progress, goal checklists, backup codes, and accessibility preferences are stored locally in your browser (e.g., `localStorage`).
  - **Ferris Extension & `ferris.js`:** Presets, fonts, spacing, overlays, timers, and saved preferences stay in your browser storage. If a site includes `ferris.js`, preferences may be shared with the extension as designed.

  ### 3. AI Features & What Is Sent
  All AI actions are **on-demand** (triggered when you click a button):
  1. **Chrome Built-in AI (Gemini Nano):** Runs locally on your device when available/configured.
  2. **Ollama:** Runs locally on your machine (e.g., `llama3.2` or your chosen model) when configured.
  3. **Groq (Optional Cloud Fallback):** Disabled by default. Requires your API key and explicit confirmation.
     - **Shorten text:** Sends selected or long paragraphs (up to the extension's batch limit) to shorten wording; *Show original* restores the source text.
     - **Fix with AI:** Sends structural metadata (such as HTML tag and class names) rather than full prose to help adapt overridden styles.
     - **Password-field guard:** Blocked on pages containing password inputs, though you should still avoid sending sensitive pages (banking, medical, private email) to any cloud provider.

  Third-party providers (such as Groq, or external links like the [Rust Playground](https://play.rust-lang.org/)) are governed by their own privacy policies and data retention settings.

  ### 4. GitHub & Third-Party Hosting
  - Hosting via GitHub Pages or viewing repositories on GitHub may involve standard infrastructure/server logs handled by GitHub.
  - If you open an issue or discussion, anything you post publicly is visible to others.

  ### 5. UK / GDPR Note
  If you act as a data controller for any hosted service or feedback channel, document your lawful basis, retention limits, and contact address for data requests. For purely client-side open-source code/extensions without a central backend, state clearly that the maintainers do not operate a telemetry database.

  ### 6. Contact
  Questions or privacy concerns: `legal+privacy@ferrisa11y.stufy.qzz.io`.

</details>

<details>
  <summary>Terms of Service</summary>

  **Last updated:** `29-12-2026`

  ### 1. Acceptance of Terms &amp; Licence
  By installing the **Ferris** extension, embedding **`ferris.js`**, or using **Ferris Learn**, you agree to these terms. All code, content, and materials in `Ferrisa11y` are licensed under **GNU GPLv3** (where a conflict exists regarding redistribution or modification rights, GPLv3 governs).

  ### 2. Scope of the Platform
  - **Ferris Learn** is an educational resource, not a certification or guarantee of employment/proficiency.
  - **Ferris** and **`ferris.js`** provide client-side accessibility controls and optional AI helpers. Website owners control how `ferris.js` and custom `data-ferris-*` attributes are deployed on their pages.

  ### 3. AI Output &amp; Accuracy Disclaimers
  - AI-generated short text, style fixes, and code feedback can contain mistakes, omissions, or unintended shifts in meaning. Always verify critical facts, numbers, security assumptions, and compiled Rust code (e.g., via `rustc` / Cargo or the [Rust Playground](https://play.rust-lang.org/)).
  - You are responsible for complying with third-party terms and API quotas if you supply your own cloud credentials (such as Groq).

  ### 4. Acceptable Use
  Do not use `Ferrisa11y` tools or repositories to distribute malware, scrape restricted services unlawfully, bypass security controls, or infringe third-party rights.

  ### 5. No Warranty &amp; Limitation of Liability
  Consistent with **GNU GPLv3** (sections 15–17) and to the fullest extent permitted by law, the project is provided **"as is"** and **"as available"**, without warranties of merchantability, fitness for a particular purpose, non-infringement, or uninterrupted availability. Maintainers are not liable for indirect, incidental, or consequential damages, data loss, or third-party AI/hosting outages.

  ### 6. Changes &amp; Termination
  We may update features, documentation, or these terms at any time by updating the revision date in the repositories. You can stop using the software at any time by uninstalling the extension or removing `ferris.js`.

  ### 7. Governing Law &amp; Contact
  Governing law: `England & Wales`.  
  Contact: `legal+privacy@ferrisa11y.stufy.qzz.io`.

</details>
