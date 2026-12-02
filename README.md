# Kota Mahesh — Portfolio Website

A responsive, minimal-white portfolio built with plain HTML, CSS, and JavaScript.

## Files

- `index.html` — page content and sections
- `styles.css` — layout, colors, typography, responsive styles
- `script.js` — mobile navigation and current year
- `assets/favicon.svg` — browser tab icon

## Run locally

No build tools or package installation are required.

1. Extract this folder.
2. Open `index.html` in a browser.

For a local development server, you can use the VS Code **Live Server** extension.

## Before publishing

1. Replace the placeholder GitHub project URL in the Sales & Order Management Analytics project card with Mahesh's actual repository URL.
2. Add LinkedIn and GitHub profile links when available.
3. Add certificate verification links if available.
4. If you want a resume download button, place the final PDF in this folder (for example, `Mahesh_Kota_Resume.pdf`) and add a link to it in `index.html`.
5. Confirm that the phone number, email, CGPA, education details, and project descriptions are correct.

The analytics chart on the featured project card is an illustrative visual only; it does not display live sales data or project output.

## Publish with GitHub Pages + Cloudflare Pages

### 1. Create a GitHub repository

1. Sign in to GitHub and create a new public repository, for example `mahesh-portfolio`.
2. Upload the contents of this folder (make sure `index.html` is at the repository root).
3. Commit the files to the `main` branch.

### 2. Connect Cloudflare Pages

1. Sign in to the Cloudflare dashboard.
2. Open **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Connect GitHub and select the `mahesh-portfolio` repository.
4. Set the production branch to `main`.
5. For a plain HTML/CSS/JS site, leave the framework preset as **None**.
6. Leave the build command empty.
7. Set the build output directory to `/` (repository root).
8. Select **Save and Deploy**.

Cloudflare will provide a `*.pages.dev` URL after deployment. Future commits to the connected production branch can trigger automatic deployments.

## Notes

- This site does not include analytics tracking, a backend, or a contact form. The contact buttons use email and phone links.
- Use HTTPS and check the deployed site on mobile before sharing it with recruiters.
