# 📚 Homework Hub

A simple homework app where your parents assign homework from work and you answer it — with a password-protected **Parent Dashboard** for reviewing answers and leaving feedback. Everything syncs through the cloud (jsonbin.io) so it works across devices.

It's a single `index.html` file — open it directly in a browser, or host it free on GitHub Pages / Netlify.

---

## One-time setup (5 minutes)

1. **Get a free jsonbin.io key**
   - Go to [jsonbin.io](https://jsonbin.io) and create a free account.
   - Open **API Keys** and copy your **Master Key** (starts with `$2a$10$...`).

2. **Open `index.html`** in a browser. You'll see the setup screen.
   - Paste your Master Key.
   - Click **➕ Create new bin** (this makes your cloud storage automatically). A Bin ID appears.
   - Choose a **parent password** (your parents will use this to open the dashboard).
   - Click **Save & start**.

That's it — you're running.

---

## Sharing between you and your parents

Both devices use the **same Master Key + Bin ID** so they see the same homework.

- On each device, open `index.html`, paste the **same Master Key** and the **same Bin ID** into the setup screen.
- Only the people with the **parent password** can open the Parent Dashboard. You (the student) don't need it to answer homework.

> 💡 Easiest way to share: host the app on GitHub Pages and send the link, or copy the `index.html` file plus the Master Key + Bin ID.

---

## How to use it

### 🎒 My Homework (student)
- See every task your parents assigned, newest first.
- Type an answer and click **Save answer**.
- **📷 Add photo of book** — snap or upload pictures of your book pages / written work (up to 6 per task). On a phone this opens the camera. Tap a thumbnail to view it full-size; the × removes it. Photos are auto-shrunk so they sync quickly.
- **✏️ Draw / write** — opens a sketchpad to do your work by hand (math working, diagrams, handwriting) with a mouse, finger, or stylus. Choose pen colours and sizes, erase, undo, or clear, then **Save drawing** — it's added like a photo and the parent can see it. Works best on a touchscreen or drawing tablet.
- When a parent leaves feedback, it shows up under the task.

### 👪 Parent Dashboard (password protected)
- **Assign new homework** — pick a subject and write the question. **Quick template** chips give you ready-made question formats (multiple choice, true/false, fill-in-the-blank, match, short/long answer, define, compare & contrast, math & word problems, reasoning) — click one to drop an editable skeleton into the box, then fill in the specifics.
- **Homework sheet** — a spreadsheet-style grid where you can edit questions inline, read the child's answers (including any photos they attached — click to enlarge), and leave feedback. Edits save when you click away.
- Status updates automatically: **Pending → Answered → Reviewed**.
- **⚙️ Settings** — change the parent password or storage connection.

---

## Notes
- The dashboard **auto-locks** so others can't get in after a parent steps away: it re-locks when you switch to the student view, when the tab is backgrounded, after 5 minutes of inactivity, or when you press **🔒 Lock**. Re-opening it always asks for the password again.
- The parent password is stored only as a one-way SHA-256 hash, not as plain text.
- All data lives in your private jsonbin bin. Keep your Master Key secret.
- Saves use "last write wins" — fine for a family, but avoid two people editing the exact same task at the same moment.
