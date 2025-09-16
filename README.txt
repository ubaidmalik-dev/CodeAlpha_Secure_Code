Secure Frontend Notes Project
Files included:
- index.html         -> Hardened (safe rendering, sanitization, uses sessionStorage)
- vulnerable.html    -> Vulnerable example (demonstrates innerHTML XSS and localStorage token)
- .eslintrc.json     -> ESLint config to catch dangerous constructs (innerHTML, eval)
- report.docx        -> MS Word report describing findings, fixes, and checklist
- project.zip        -> Zip archive of this project (created in /mnt/data)

How to use:
Open index.html in a browser to see the hardened demo.
Open vulnerable.html to test the vulnerable behavior (enter <img src=x onerror=alert(1)> as a note).
Run ESLint (node/npm required): npx eslint vulnerable.html
