# 📘 Mozakra (مذاكرة) — AI Study Coach & Spaced Repetition Engine

An end-to-end **n8n automation system** (no chatbots, no Meta APIs) that turns raw lecture PDFs into structured Google Docs study packs, validated question banks, and personalized daily 5-minute quizzes powered by the **Leitner Spaced Repetition Algorithm**.

🔗 **Live Interactive Portfolio:** [adhmabbas.github.io/Mozakra-AI-Study-Coach](https://adhmabbas.github.io/Mozakra-AI-Study-Coach/)

---

## 💡 How It Works (In 30 Seconds)

1. **Teacher Drops a PDF:** Uploading a lecture to Google Drive triggers n8n to extract text and call **Gemini** for a structured summary, key terms, and 14 MCQs.
2. **Code Validates AI Output:** A JavaScript node filters out malformed questions (duplicate options, `"All of the above"`, invalid answer keys) and enforces a minimum of 8 valid questions before saving to **Google Docs** & **Google Sheets**, then emails the teacher.
3. **Daily 7:00 AM Adaptive Quizzes:** Every morning, n8n picks up to **5 due flashcards** per active student—prioritizing previously missed questions, lower Leitner boxes, and oldest due dates—and sends a private one-time quiz link via **Gmail**.
4. **Instant Grading & Box Progression:** Submitting the web quiz grades answers immediately, displays explanations, locks the token against retakes, and moves cards across **4 Leitner Boxes** (`1 → 3 → 7 → 14 days`, or back to `Box 1` on a wrong answer).
5. **Weekly Digest & Error Monitoring:** Every Friday at 16:00, the teacher receives an automated report covering average scores, weakest topics, and hardest questions—while a global error workflow logs any failure to Google Sheets and sends red HTML alerts.

---

## 🏗️ System Architecture

### 1. Teacher Side & Weekly Report (`workflows-public/Teacher Side & Weekly Report.json`)
![Teacher Workflow](assets/Screenshot%202026-12-13%20132900.png)

### 2. Student Side & Quiz Engine (`workflows-public/Student Side.json`)
![Student Workflow](assets/Screenshot%202026-12-13%20143313.png)

### 3. Global Error Handler (`workflows-public/Error Handling.json`)
![Error Workflow](assets/Screenshot%202026-12-13%20143253.png)

---

## 🗄️ Google Sheets Database (7 Tabs)

| Tab | Purpose |
| :--- | :--- |
| **`Students`** | Student roster (`student_id`, `name`, `email`, `active`) |
| **`Lectures`** | Uploaded PDFs, Google Doc Study Pack URLs, accepted/dropped question counts |
| **`Questions`** | Validated MCQ bank with `topic`, options `A–D`, `answer`, and `explanation` |
| **`Cards`** | `Student × Question` spaced repetition state (`box`, `due_date`, `last_result`, `times_seen`, `times_wrong`) |
| **`Quizzes`** | Daily quiz sessions, single-use security `token`, `status`, and `score` |
| **`Settings`** | Dynamic configuration (`teacher_email`, `quiz_link`, `course`, `lectures_folder_id`) |
| **`Errors`** | Centralized failure log with node name, categorized error trace, and n8n execution URL |

---

## 📸 Live Output Previews

| Study Pack Email (Baby Blue HTML) | Instant Grading & Explanations | One-Time Token Protection |
| :---: | :---: | :---: |
| ![Study Pack Email](assets/Screenshot%202026-12-13%20133251.png) | ![Quiz Result](assets/Screenshot%202026-12-13%20142138.png) | ![Quiz Locked](assets/Screenshot%202026-12-13%20142149.png) |

---

## 🚀 Quick Setup

1. **Create the Google Sheet:** Set up a spreadsheet named `Mozakra` with the 7 tabs listed above.
2. **Import Workflows:** Import the 3 sanitized JSON files from `/workflows-public` into n8n and connect your **Google Drive, Docs, Sheets, Gmail, and Gemini** credentials.
3. **Configure `Settings`:** Add `teacher_email`, `course`, `lectures_folder_id`, and the production URL of the `Open Quiz` webhook (`quiz_link`).
4. **Activate:** Publish both `Teacher Side` and `Student Side`, and link `Error Handling` in their workflow settings.

---

Built with 💙 using **n8n**, **Google Gemini**, and **Google Workspace** by [Adham Ahmed Abbas](https://github.com/adhmabbas).