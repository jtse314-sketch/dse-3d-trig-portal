# Option A Automation & Teacher Guide — HKDSE 3D Trigonometry Portal

This portal (`index.html`) loads all questions dynamically from `questions.json` (with `questions.js` as a local `file://` fallback).

## 1. How Submissions Work (Gmail → AI → Portal)

Your Gmail account (`jtse314@gmail.com`) is already connected in Antigravity.

- **Student Submissions → Tab 2 (`Learning Difficulties`):**
  - Students use **Tab 3** to send an email to `jtse314@gmail.com` with subject starting with **`[3D Math]`** and attach a photo of their question.
  - The scheduled Antigravity automation checks unread emails matching `subject:[3D Math] has:attachment is:unread`, downloads the photo, generates an interactive 3D visualizer using `/dse-3d-trig-visualizer`, appends it to `studentQuestions` in `questions.json` (with `"status": "draft"`), syncs `questions.js`, marks the email as read, and replies to the student with the portal link!
- **Teacher Additions → Tab 1 (`Teacher's Picks`):**
  - **Method 1 (Email):** Send an email to `jtse314@gmail.com` with subject starting with **`[Tab 1]`** (attach a photo or write e.g. `HKDSE 2025 Q18`). The automation generates the visualizer, marks it `"status": "verified"`, and adds it to `teacherQuestions`.
  - **Method 2 (Direct in Antigravity):** Simply tell Antigravity: *"Add HKDSE 2025 Q18 to Tab 1 of my 3D trig portal"* and it will build the file and update `questions.json` + `questions.js`.

## 2. Ready-to-Use Antigravity Scheduled Automation Prompt

When you activate the scheduled automation (via `/automation` or by telling me your preferred cadence), this self-contained prompt runs automatically:

```text
Check Gmail (jtse314@gmail.com) for unread emails matching either:
1. `subject:"[3D Math]" is:unread` (Student submissions → Tab 2)
2. `subject:"[Tab 1]" is:unread` (Teacher additions → Tab 1)

If there are no matching unread emails, stop immediately and report "No new 3D math submissions."

For each matching email:
1. Read the email body and download any attached question image(s) to `C:\Users\jtse\.gemini\antigravity\scratch\dse-3d-trig-portal\inbox\`.
2. Read the `dse-3d-trig-visualizer` skill (`C:\Users\jtse\.gemini\config\plugins\hkdse-math-assistant\skills\dse-3d-trig-visualizer\SKILL.md`).
3. Analyze the 3D trigonometry question and solve it strictly using HKDSE Compulsory Part 2D-triangle methods (no 3D vectors). Independently verify all numerical answers.
4. Generate a standalone, mobile-safe Three.js HTML visualizer saved to `C:\Users\jtse\.gemini\antigravity\scratch\dse-3d-trig-portal\questions\<slug>.html` matching the style and controls of `questions/ce-2009-q6.html`.
5. Update both `questions.json` and `questions.js`:
   - For `[3D Math]`: add to `studentQuestions` with `"status": "draft"`, an anonymous `stuckNote`, and today's date.
   - For `[Tab 1]`: add to `teacherQuestions` with `"status": "verified"`.
6. If a git remote (GitHub Pages) or Firebase Hosting project is configured in the folder, deploy the updated site.
7. Mark the processed Gmail message as read (and add label `3D-Math-Processed` if available), and send a brief reply confirming the 3D visualizer has been added to the portal.
```

## 3. Hosting & Embedding in Google Sites

1. **Host the folder** (`C:\Users\jtse\.gemini\antigravity\scratch\dse-3d-trig-portal`) on **GitHub Pages** (free) or **Firebase Hosting** (free Spark tier).
2. In **Google Sites**, click **Insert → Embed → By URL**, paste your hosted URL, and stretch the embed block to full page width.
3. From then on, whenever `questions.json` is updated and deployed, **Tab 1 and Tab 2 inside Google Sites update automatically**—no manual editing in Google Sites needed!
