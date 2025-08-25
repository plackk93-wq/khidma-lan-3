
# khidma-landing

Landing page + simple client-side admin gate.

## Quick start

1. Upload these files to a **public** GitHub repository named `khidma-landing`.
2. Enable **Settings → Pages** → Source: *Deploy from a branch*, Branch: `main`, Folder: `/ (root)`.
3. Your site will be available at: `https://USERNAME.github.io/khidma-landing/`.

### Change admin password

- Default password: **khidma123**
- Generate a new SHA-256 hex at `/tools/password.html` after deployment
- Replace `STORED_HEX_HASH` in `js/admin.js` with the new hex and push.

### Contact form

Replace `YOUR_FORMSPREE_ENDPOINT` inside `index.html` with your endpoint.
