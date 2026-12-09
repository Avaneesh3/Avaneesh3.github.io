# Avaneesh Kolhatkar — Personal Portfolio

A minimal, responsive, static portfolio website designed for GitHub Pages.

## 1. Personalize before publishing

Open `index.html` and replace these placeholders:

- `avaneesh.kolhatkar@gmail.com` with your preferred public contact email.
- `YOUR_GITHUB_USERNAME` with your GitHub username.
- `YOUR_LINKEDIN_USERNAME` with your LinkedIn profile slug.

Review the wording, dates, project descriptions and education details before publishing. The project summaries are concise versions of the information in the résumé; add more technical details as you wish.

## 2. Add your résumé PDF

Create the `assets` folder if needed and copy your final résumé PDF into it with this exact filename:

`Avaneesh_Kolhatkar_CV.pdf`

The “View résumé” link in the website points to that file. If you prefer a different filename, update the link in `index.html`.

## 3. Publish with GitHub Pages

1. Sign in to GitHub and create a **public** repository named exactly `YOUR_GITHUB_USERNAME.github.io`.
2. Upload all the files and folders from this project. The `index.html` file must be at the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then click **Save**.
6. Wait a minute or two. Your site will be available at:
   `https://YOUR_GITHUB_USERNAME.github.io`

If you already have a GitHub Pages repository with a different name, the site URL will usually include the repository name, for example `https://YOUR_GITHUB_USERNAME.github.io/REPOSITORY_NAME/`.

## 4. Optional: use Git from your computer

After creating the repository, run these commands from this project folder:

```bash
git init
git add .
git commit -m "Create personal portfolio"
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/YOUR_GITHUB_USERNAME.github.io.git
git push -u origin main
```

## 5. Before sharing the website

- Test the website on a phone and desktop.
- Check every link and confirm your contact details are correct.
- Make sure the résumé PDF is present and opens.
- Only publish contact details you are comfortable making public.
- Add project repository links and screenshots when they are ready.

## Files

- `index.html` — page content and sections
- `styles.css` — layout, typography, colours and responsive styling
- `script.js` — mobile navigation and current year
- `assets/favicon.svg` — simple monogram favicon
- `assets/Avaneesh_Kolhatkar_CV.pdf` — add your résumé PDF here
