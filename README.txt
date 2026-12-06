Quality Assurance Unit website, Faculty of Medicine, Alexandria University

index.html   The whole site (HTML, CSS, JS). Opens by double-click, no build step.
             Images are embedded inside it, so the file works on its own.
assets/      The original logo, announcement posts and team photos as separate
             files, in case you want to reuse them or host images separately.

How to edit content: open index.html and search for these arrays in the <script>:
  NEWS (announcements), EV (events), JOBS, MEM (team members), T (all text).
Each text has an English and an Arabic version, in that order.

Notes
- Fonts (Plus Jakarta Sans, Cairo) load from Google Fonts, so they need internet.
- Social buttons, the contact email and most events, jobs and members are placeholders.
