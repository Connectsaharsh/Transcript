# MBA Interview Prep — starter website

This is a static HTML/CSS/JavaScript prototype for the MBA interview platform.

## Preview locally
Open `index.html` in a browser.

## Deploy free on Vercel
1. Create a free account at https://vercel.com/
2. Create a GitHub account at https://github.com/ (if you do not already have one).
3. Create a new GitHub repository, for example `mba-interview-prep`.
4. Upload `index.html` to the repository root and commit the change.
5. In Vercel, choose **Add New → Project**, import that GitHub repository, and deploy.
6. Vercel will provide a public URL. You can use the free `vercel.app` subdomain.

No build command or framework is needed for this static prototype.

## Important before public launch
- The profiles currently shown are illustrative sample data, not real verified interviews.
- The transcript submission form is a visual demo only. It does not send or store submissions.
- Before inviting submissions, connect the form to a real destination such as Google Forms/Sheets, Formspree, or a backend with an admin approval process.
- Replace sample entries with content you have permission to publish, with appropriate attribution and privacy safeguards.
- This is a front-end prototype. It does not yet include a secure admin login, database, or server-side content management.

## Editing sample content
Open `index.html` in a text editor. The sample interview records are in the JavaScript `interviews` array, and the MBA 101 subjects are in the `subjects` array.
