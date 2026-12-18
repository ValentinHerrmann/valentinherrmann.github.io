---
title: "Examance"
order: 3
excerpt: "Write LaTeX exams, grade them anonymously, and run your whole school year (courses, gradebook, criterion sheets) with end-to-end encrypted student data"
header:
  image: examance/banner.jpg
  teaser: examance/overview.jpg
---

# Anonymous exam grading, privacy first

Teachers create exams in LaTeX, print booklets with pseudonym QR codes, and grade student submissions anonymously. All personal data, scans, and grades are encrypted directly in the browser (AES-256-GCM): the server only ever sees ciphertext, or, in hybrid mode, never sees student data at all.

Since the first beta, Examance has grown from an exam tool into a companion for the whole school year: **courses and a gradebook**, **criterion sheets for presentations and projects**, **classroom participation on a seating plan**, **returning results and handling objections online**, and an **optional AI agent connector (MCP)** that keeps the teacher in charge.

<div style="display: flex; flex-wrap: wrap; gap: 1rem 2rem; align-items: center; margin: 1.25rem 0 1.25rem 0; font-size: 0.95rem; line-height: 1.5;">
  <span><i class="fas fa-external-link-alt" style="opacity:0.7; margin-right:0.35rem;"></i><strong>Beta:</strong> <a href="https://examance.de" target="_blank" rel="noopener">examance.de</a></span>
  <span><i class="fas fa-book" style="opacity:0.7; margin-right:0.35rem;"></i><strong>Documentation (User+Operator+Developer) (DE, EN):</strong> <a href="https://docs.examance.de/">Docs</a> &middot; <a href="https://docs.examance.de/user/">User guide</a></span>
  <span><i class="fab fa-github" style="opacity:0.7; margin-right:0.35rem;"></i><strong>Source:</strong> <a href="https://github.com/ValentinHerrmann/Examance" target="_blank" rel="noopener">ValentinHerrmann/Examance</a> <small style="opacity:0.7;">(GPLv3)</small></span>
  <span><i class="fas fa-file-pdf" style="opacity:0.7; margin-right:0.35rem;"></i><strong>Pitch Slides (DE):</strong> <a href="https://docs.examance.de/pitches/examance-ui.pdf">UI Tour</a> &middot; <a href="https://docs.examance.de/pitches/examance-info.pdf">Tech &amp; Privacy</a> &middot; <a href="https://docs.examance.de/user/material">All material</a></span>
</div>

<div class="notice" style="display: flex; align-items: center; justify-content: space-between; gap: 1.5rem; flex-wrap: wrap; margin: 1.5rem 0 2rem 0 !important; padding: 1.1rem; border-radius: 10px;">
  <div style="flex: 1 1 300px; min-width: 240px;">
    <h4 style="margin: 0 0 0.4rem 0;"><i class="fas fa-user-plus"></i> Requesting Beta Access</h4>
    <p style="margin: 0 0 0.5rem 0; font-size: 0.9rem; line-height: 1.5;">
      The beta instance is live at <a href="https://examance.de" target="_blank" rel="noopener">examance.de</a>.
    </p>
    <p style="margin: 0; font-size: 0.9rem; line-height: 1.5;">
      <strong>People who know me personally</strong> can request an account directly on the login page via the <em>"Request an account"</em> button.
    </p>
  </div>
  <div style="flex: 0 0 280px; max-width: 100%;">
    <a href="/examance/requestaccount.png"><img src="/examance/requestaccount.png" alt="Request an account on Examance sign-in page" style="border-radius: 8px; border: 1px solid rgba(255,255,255,0.15); box-shadow: 0 4px 12px rgba(0,0,0,0.3); display: block;"></a>
  </div>
</div>

---

<figure class="third">
  {% include pdf-preview.html pdf="https://docs.examance.de/posters/examance-story-sonntag.pdf" alt="Poster: Sunday evening" %}
  {% include pdf-preview.html pdf="https://docs.examance.de/posters/examance-story-schuljahr.pdf" alt="Poster: A school year" %}
  {% include pdf-preview.html pdf="https://docs.examance.de/posters/examance-story-stimmen.pdf" alt="Poster: Voices" %}
  <figcaption><b>For the notice board (A2):</b> three promotional story posters: <a href="https://docs.examance.de/posters/examance-story-sonntag.pdf">Sunday evening, free this time</a> &middot; <a href="https://docs.examance.de/posters/examance-story-schuljahr.pdf">A school year, no retyping</a> &middot; <a href="https://docs.examance.de/posters/examance-story-stimmen.pdf">"I enjoy grading again."</a></figcaption>
</figure>

---

## Why Examance

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 1rem; margin: 1.5rem 0;">
  <div class="notice" style="margin:0 !important; padding:1.1rem; border-radius:10px;">
    <h4 style="margin-bottom:0.4rem;"><i class="fas fa-user-secret"></i> Fair &amp; Anonymous</h4>
    <p style="font-size:0.9rem; line-height:1.4; margin:0;">QR pseudonyms hide student identities until grading ends, eliminating unconscious bias and halo effects.</p>
  </div>
  <div class="notice" style="margin:0 !important; padding:1.1rem; border-radius:10px;">
    <h4 style="margin-bottom:0.4rem;"><i class="fas fa-pen-nib"></i> Real Paper Exams</h4>
    <p style="font-size:0.9rem; line-height:1.4; margin:0;">Students write by hand. Teachers grade on screen (with a pen on a tablet) via one-pass batch scans, or directly on paper with manual score entry.</p>
  </div>
  <div class="notice" style="margin:0 !important; padding:1.1rem; border-radius:10px;">
    <h4 style="margin-bottom:0.4rem;"><i class="fas fa-calendar-alt"></i> The Whole School Year</h4>
    <p style="font-size:0.9rem; line-height:1.4; margin:0;">Courses, gradebook, oral grades, collected grades, presentations and participation, all in one place and carried over into the next year.</p>
  </div>
  <div class="notice" style="margin:0 !important; padding:1.1rem; border-radius:10px;">
    <h4 style="margin-bottom:0.4rem;"><i class="fas fa-shield-alt"></i> Zero-Knowledge Privacy</h4>
    <p style="font-size:0.9rem; line-height:1.4; margin:0;">Client-side AES-256-GCM encryption built for German schools (DSGVO). Server administrators cannot read student names or marks.</p>
  </div>
</div>

Everything is optional: features you don't need (courses, gradebook, criterion sheets, seating plans, scans, on-screen grading, MC detection, sending results, …) can be switched off per teacher, or hidden by admins per account or domain. The interface is available in German and English, works on desktops, iPads and phones, and supports keyboard and screen-reader use.

---

## Workflow: From Question Bank to Final Grades

### 1. Create: LaTeX Library &amp; Exam Builder

Write reusable exercises in LaTeX with a live in-browser preview (XeLaTeX compiled to WebAssembly). The preview updates within a fraction of a second while you type, and you can **click directly into the PDF** to edit: the cursor lands on the exact character in the LaTeX source. Total marks compute automatically from points declared in code. On the server, a whole exam compiles in under two seconds.

<figure class="half">
  <a href="/examance/t-exercise-editor.jpg"><img src="/examance/t-exercise-editor.jpg" alt="LaTeX Exercise Editor" style="border-radius:10px;"></a>
  <a href="/examance/t-exam-layout.jpg"><img src="/examance/t-exam-layout.jpg" alt="Exam layout step with presets and live sample page" style="border-radius:10px;"></a>
  <figcaption><b>Left:</b> Exercise editor with live preview; points tally automatically from LaTeX commands (<code>\BE</code>). <b>Right:</b> The layout step: pick a preset (grade in Examance, booklet, anonymous on paper with stickers, personalised copies, or classic with names) and see a sample page explaining every marker.</figcaption>
</figure>

* **Modular exercise pool:** favorites, archive, bulk editing, versioned updates, and department-wide sharing of exercises, criterion sheets and **whole exams**; shared items can be copied and re-shared as your own versions.
* **Groups &amp; retakes in one exam:** versions A–D against copying and retakes (N, N2, …) with their own exercises, one scan upload for all versions and results per version.
* **Flexible Multiple Choice:** single- or multiple-select with configurable penalty rules (clamped at zero) and LaTeX in answer options.
* **Print-ready output:** student booklets, cover sheets, and marking schemes; double-sided or A3 booklet printing, page codes for multi-sheet exams, squared, lined or dotted extra paper, and a font size of 10, 11 or 12&nbsp;pt per exam.
* **QR codes your way:** name stickers with a personal key, or each student's QR code printed directly on a personalised copy with a cut-off name corner.
* **Fair conditions:** working and reading times per exam, time extensions per student (minutes or percent) and large-print A3 copies; open all times in the Examtimer.

#### Interactive Showcase: One Source, Two Sheets
A single LaTeX source file generates both student answer booklets (lines, grids, fill-ins) and teacher solutions (sample answers, marking criteria).

<figure class="full">
  <a href="/examance/snippets.png"><img src="/examance/snippets.png" alt="LaTeX Snippets" style="border-radius:10px;"></a>
  <figcaption><b>LaTeX Snippets:</b> Pre-built formatting blocks for tables, coordinate grids, and code listings.</figcaption>
</figure>

{% include synced-pdf-viewer.html
  left_pdf="/examance/snippets_template.pdf"
  right_pdf="/examance/snippets_solution.pdf"
  left_title="Template (Student Sheet)"
  right_title="Solution (Teacher Sheet)"
  id="examance-snippets-viewer"
%}

---

### 2. Grade: QR Codes, Exercise Passes &amp; Pen Input

Students write exams on paper. The entire class stack is scanned into a single PDF, automatically split by QR pseudonyms, and presented for on-screen grading, either student by student or **exercise by exercise**: one part for all students at a time, with only that part of the scan and the sample solution right beside it.

<figure class="half">
  <a href="/examance/t-grading-pass.jpg"><img src="/examance/t-grading-pass.jpg" alt="Grading exercise by exercise with the sample solution beside the scan" style="border-radius:10px;"></a>
  <a href="/examance/t-mc-review.jpg"><img src="/examance/t-mc-review.jpg" alt="Multiple Choice Review" style="border-radius:10px;"></a>
  <figcaption><b>Left:</b> An exercise pass: the sample solution next to the cropped scan, stamps on the left, arrow keys or "Next ungraded" to move on. <b>Right:</b> Machine-read multiple choice marks flagged for rapid teacher verification, now also on phones.</figcaption>
</figure>

* **One-pass scan import:** automatically separates booklet pages and pairs them to pseudonym IDs; unrecognised pages can be arranged by hand, tilted pages straightened, and late extra sheets added to the right scan.
* **Grading with a pen:** built for iPad and Apple Pencil, with palm rejection, undo/redo, erasing by scribbling, draggable stamps and text, a left-handed layout, and automatic saving.
* **Self-filling score boxes:** points per exercise and part, total and grade appear on the graded PDF while you work, plus a preliminary grade projected from what's graded so far.
* **Human-in-the-loop MC:** computer vision flags ambiguous, faint, or crossed-out marks for teacher confirmation.
* **Paper-only fallback:** grade physical papers traditionally and input scores via quick keyboard entry or Excel paste (<a href="/examance/t-paper-entry.jpg">view paper entry</a>).

---

### 3. Return: Encrypted Result Links &amp; Objections

Graded exams go back to students as personal, encrypted, view-only links (by e-mail, via Artemis or as a Mebis feedback ZIP), optionally with the sample solution, the grading key and class statistics. Students can **object per (sub)exercise** right on their result page; teachers answer on the grading page and the updated grading appears under the same link.

<figure class="half">
  <a href="/examance/t-student-result.jpg"><img src="/examance/t-student-result.jpg" alt="Student result page with graded scan, sample solution and objection form" style="border-radius:10px;"></a>
  <a href="/examance/t-objections.jpg"><img src="/examance/t-objections.jpg" alt="Teacher view of student objections" style="border-radius:10px;"></a>
  <figcaption><b>Left:</b> What students see: their graded scan, the sample solution and the objection form. <b>Right:</b> The teacher's objection inbox, sorted by exercise and still anonymous until names are shown.</figcaption>
</figure>

* **Delivery tracking:** see who did not receive their result, with bounced-mail detection and resending.
* **Sensible file names:** downloads are named by date, subject, class and exam type, so they sort by themselves.

---

### 4. Analyze: Real-Time Statistics &amp; Difficulty Drift

Results appear immediately as grading progresses: grade distribution curves, class averages, and borderline candidates are computed on the fly.

<figure class="half">
  <a href="/examance/t-results.jpg"><img src="/examance/t-results.jpg" alt="Exam Results &amp; Grade Distribution" style="border-radius:10px;"></a>
  <a href="/examance/09b-variant-comparison.jpg"><img src="/examance/09b-variant-comparison.jpg" alt="Variant Difficulty Comparison" style="border-radius:10px;"></a>
  <figcaption><b>Left:</b> Instant grade curves and candidate score distributions. <b>Right:</b> Automated statistical check detects unfair difficulty gaps between exam variants (e.g., Group A vs B).</figcaption>
</figure>

* **Fairness checks:** alerts teachers when Group A and B deviate significantly (&ge;15 percentage points).
* **Longitudinal exercise tracking:** historical exercise performance across cohorts to refine question difficulty; anonymous statistics can be kept even after results are deleted.
* **Encrypted export:** export anonymized data or full encrypted grade archives into school spreadsheets.

---

## Beyond Exams: Courses, Gradebook &amp; Classroom

### Courses &amp; Gradebook

Classes become **courses** that live across exams and school years: time extensions and large-print needs are kept, a class moves into the next school year with one click, and Oberstufe courses span four half-years in one gradebook.

<figure class="half">
  <a href="/examance/t-gradebook.jpg"><img src="/examance/t-gradebook.jpg" alt="Course gradebook showing each student's development over the year" style="border-radius:10px;"></a>
  <a href="/examance/t-seating-plan.jpg"><img src="/examance/t-seating-plan.jpg" alt="Full-screen seating plan for logging participation" style="border-radius:10px;"></a>
  <figcaption><b>Left:</b> The gradebook: exams, oral and other grades side by side, each student's development over the year and a suggested report grade. <b>Right:</b> Participation on the seating plan: tap a student to log a symbol or grade, also on the phone.</figcaption>
</figure>

* **One-tap grades:** 1–6 with +/−, 0–15 points or symbols, entered right in the table, with undo; import from pasted lists, CSV or Mebis.
* **Collected grades (Sammelnoten):** combine many small quizzes into one grade, with rules for absences and score import from Artemis or Mebis.
* **Classroom participation:** log contributions on a class list or a full-screen seating plan, with a complete log per student and a suggested grade; reusable rooms and seating plan export (PNG, SVG, PDF).

### Criterion Sheets for Presentations &amp; Projects

Not everything is a written exam. **Criterion sheets** (rubrics) grade presentations, projects and practical work, per criterion or as a grade, for a whole group or for each member individually.

<figure class="half">
  <a href="/examance/t-presentation-plan.jpg"><img src="/examance/t-presentation-plan.jpg" alt="Presentation plan with groups, dates and topics" style="border-radius:10px;"></a>
  <a href="/examance/t-rubric-grading.jpg"><img src="/examance/t-rubric-grading.jpg" alt="Grading a presentation with a criterion sheet" style="border-radius:10px;"></a>
  <figcaption><b>Left:</b> Plan groups, order, dates and topics beforehand, or show the plan on a projector and sort students live. <b>Right:</b> Grade on the day, criterion by criterion; group criteria apply to everyone, individual ones per person.</figcaption>
</figure>

* **Self-organised teams:** students sign up for project and presentation teams through a class link or QR code, with team sizes, topics and optional one-time codes.
* **Print &amp; send:** compact printed sheets (one page per grade), schedules, and filled sheets sent to students by link, e-mail, Artemis or Mebis.

---

## AI Agents (MCP): Optional, Local, Teacher-Controlled

<div style="display: flex; align-items: flex-start; justify-content: space-between; gap: 1.5rem; flex-wrap: wrap; margin: 1rem 0 1.5rem 0;">
  <div style="flex: 1 1 340px; min-width: 260px;">
    <p>Teachers who want to can connect an AI agent such as Claude Code, Claude Desktop or a local model in LM Studio through a downloadable <b>MCP connector</b>. The agent runs on the teacher's own computer; Examance itself never talks to an AI provider.</p>
    <ul>
      <li><b>Exercise &amp; exam authoring:</b> browse the library, write and compile new exercises and MC questions, assemble exams and build criterion sheets.</li>
      <li><b>Grading assistance:</b> suggest points and mark scans with ticks, stamps and short corrections, following the teacher's grading rules.</li>
      <li><b>Teacher stays in charge:</b> suggestions count only after the teacher confirms them, one by one, in a separate review tab.</li>
      <li><b>Strict permissions:</b> time-limited tokens with per-permission checkboxes; student data only when an admin allows it, and only with a local AI.</li>
    </ul>
  </div>
  <div style="flex: 0 0 300px; max-width: 100%;">
    <a href="/examance/t-agent-access.jpg"><img src="/examance/t-agent-access.jpg" alt="Creating an agent access token with fine-grained permissions" style="border-radius: 8px; border: 1px solid rgba(255,255,255,0.15); box-shadow: 0 4px 12px rgba(0,0,0,0.3); display: block;"></a>
  </div>
</div>

---

## Security &amp; Privacy by Design

Built specifically around German public school compliance (DSGVO / GDPR).

<div style="display: grid; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); gap: 1rem; margin: 1.5rem 0;">
  <div class="notice" style="margin:0 !important; padding:1.1rem; border-radius:10px;">
    <h4 style="margin-bottom:0.4rem;"><i class="fas fa-lock"></i> Client-Side E2EE</h4>
    <p style="font-size:0.9rem; line-height:1.4; margin:0;">Student names, scans, and grades are encrypted via AES-256-GCM in the browser before upload. Pseudonyms use a key per exam, so the server can't link students across exams.</p>
  </div>
  <div class="notice" style="margin:0 !important; padding:1.1rem; border-radius:10px;">
    <h4 style="margin-bottom:0.4rem;"><i class="fas fa-laptop"></i> Server or Local</h4>
    <p style="font-size:0.9rem; line-height:1.4; margin:0;">Teachers choose: everything encrypted on the server, or hybrid mode where the exercise library is on the server and student identities and grades stay 100% on their own device.</p>
  </div>
  <div class="notice" style="margin:0 !important; padding:1.1rem; border-radius:10px;">
    <h4 style="margin-bottom:0.4rem;"><i class="fas fa-key"></i> Passkey &amp; 2FA Auth</h4>
    <p style="font-size:0.9rem; line-height:1.4; margin:0;">256-bit encryption keys unlocked via WebAuthn Passkeys or Argon2id passwords. Emergency recovery codes prevent accidental data loss; on phones, passkey sign-in starts with one tap.</p>
  </div>
  <div class="notice" style="margin:0 !important; padding:1.1rem; border-radius:10px;">
    <h4 style="margin-bottom:0.4rem;"><i class="fas fa-server"></i> Zero Server Knowledge</h4>
    <p style="font-size:0.9rem; line-height:1.4; margin:0;">The backend stores only ciphertext blobs. Even root server admins cannot view exam grades, student identities, or scanned scripts.</p>
  </div>
  <div class="notice" style="margin:0 !important; padding:1.1rem; border-radius:10px;">
    <h4 style="margin-bottom:0.4rem;"><i class="fas fa-school"></i> School Control (DSGVO)</h4>
    <p style="font-size:0.9rem; line-height:1.4; margin:0;">Self-hosted via Docker with compliance documentation (DPIA, records of processing, DPA template, breach checklist), a 7-day trash and full data export per account.</p>
  </div>
  <div class="notice" style="margin:0 !important; padding:1.1rem; border-radius:10px;">
    <h4 style="margin-bottom:0.4rem;"><i class="fas fa-user-check"></i> No Automatic AI Grading</h4>
    <p style="font-size:0.9rem; line-height:1.4; margin:0;">Teachers retain 100% evaluation control. AI agents are opt-in, run locally, and can only suggest; nothing counts until the teacher confirms it.</p>
  </div>
</div>

---

## Tech Stack

<div style="display: flex; flex-wrap: wrap; gap: 0.5rem; margin-bottom: 2rem;">
  <span class="btn btn--inverse btn--small" style="cursor:default;">Frontend: SvelteKit (Svelte 5) &amp; TypeScript</span>
  <span class="btn btn--inverse btn--small" style="cursor:default;">Browser Crypto: Web Crypto API (AES-256-GCM)</span>
  <span class="btn btn--inverse btn--small" style="cursor:default;">Browser LaTeX: XeLaTeX (WebAssembly)</span>
  <span class="btn btn--inverse btn--small" style="cursor:default;">Backend: FastAPI (Python) &amp; Docker</span>
  <span class="btn btn--inverse btn--small" style="cursor:default;">Database: PostgreSQL &amp; Redis</span>
  <span class="btn btn--inverse btn--small" style="cursor:default;">Server LaTeX: sandboxed TeX Live (XeLaTeX)</span>
  <span class="btn btn--inverse btn--small" style="cursor:default;">AI Connector: Model Context Protocol (MCP)</span>
  <span class="btn btn--inverse btn--small" style="cursor:default;">Tests: Vitest, Playwright &amp; pytest</span>
</div>

---

## Information Posters (German)

<figure class="half">
  {% include pdf-preview.html pdf="https://docs.examance.de/posters/examance-ui.pdf" pages="1,2" alt="Poster Screenshot Tour" %}
  <figcaption><b>Screenshot tour (A3):</b> Overview of creating exams, paper/screen grading, and results. &middot; <a href="https://docs.examance.de/posters/examance-ui.pdf"><i class="fas fa-file-pdf"></i> Download PDF</a></figcaption>
</figure>

<figure class="half">
  {% include pdf-preview.html pdf="https://docs.examance.de/posters/examance-info.pdf" pages="1,2" alt="Poster Architecture &amp; Privacy" %}
  <figcaption><b>Architecture &amp; Privacy (A3):</b> Technical breakdown of cryptography and school deployment. &middot; <a href="https://docs.examance.de/posters/examance-info.pdf"><i class="fas fa-file-pdf"></i> Download PDF</a></figcaption>
</figure>
