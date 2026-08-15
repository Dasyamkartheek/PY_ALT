# ALT-F5 Coding Exam Portal

Academic Precision - Modern Coding Exam Portal UI Prototype designed and exported from Stitch.

## Features & Screens

The prototype has been wired up so that all buttons and links navigate between pages seamlessly.

### 🔐 Authentication & Access
- **[index.html](file:///d:/PROJECTS/ALT/index.html) (Secure Login Portal):**
  - Toggle between **Student** and **Teacher / Admin** roles.
  - Submitting as a **Student** navigates to the **Student Exam Interface**.
  - Submitting as a **Teacher / Admin** navigates to the **Teacher Dashboard**.

### 👩‍🏫 Teacher / Admin Experience
- **[dashboard.html](file:///d:/PROJECTS/ALT/dashboard.html) (Exam Management Dashboard):**
  - Overview of live exams, upcoming quizzes, grading lists, and student roster statistics.
  - Action button to **Monitor Exam** under the live exam card.
  - Action button to **Create New Exam**.
- **[live_exam_monitoring.html](file:///d:/PROJECTS/ALT/live_exam_monitoring.html) (Live Exam Monitoring):**
  - Real-time roster overview showing each student's progress and active status.
  - Bento-style side panel displaying live activity feed notifications (tab switching warnings, question completions, idle states).
- **[assign_exams.html](file:///d:/PROJECTS/ALT/assign_exams.html) (Assign Exams to Students):**
  - Roster manager to allocate and dispatch specific questions, exams, or access permissions to students.
- **[create_exam.html](file:///d:/PROJECTS/ALT/create_exam.html) (Create New Coding Exam):**
  - Form interface to configure exam details (course, duration, timing) and build question lists.

### 🧑‍🎓 Student Experience
- **[coding_exam.html](file:///d:/PROJECTS/ALT/coding_exam.html) (Coding Exam Interface):**
  - High-fidelity visual interface resembling a modern developer IDE.
  - Left pane: Markdown-rendered problem description, constraints, examples, and test cases.
  - Right pane: Dark-theme coding workspace simulating code execution.
  - Footer action controls: "Previous", "Next", "Run Code", and "Submit Answer" (navigates back to logout/login portal).

---

## How to Run Locally

You can preview the prototype in your browser by running the local development server:

```bash
# Start the local development server (runs browser-sync on port 3000)
npm run dev
```

If you don't have Node.js installed, you can also spin up a quick Python local server:

```bash
python -m http.server 3000
```
Then visit `http://localhost:3000` in your web browser.
