# Eshaan Raza Khan — Developer Portfolio

Personal portfolio website built with **HTML5** and **CSS3**, showcasing my projects—including **INTRUST**—along with direct links to my **GitHub** and **LinkedIn** profiles.

## Live Links

- **GitHub:** [github.com/eshaanrazakhan08-cloud](https://github.com/eshaanrazakhan08-cloud)
- **LinkedIn:** [linkedin.com/in/eshaan-raza-khan-37a489444](https://www.linkedin.com/in/eshaan-raza-khan-37a489444/)
- **Featured Project (INTRUST):** [github.com/eshaanrazakhan08-cloud/INTRUST](https://github.com/eshaanrazakhan08-cloud/INTRUST/)

## Project Structure

```text
├── index.html   # Portfolio HTML markup
├── style.css    # Responsive dark-theme styling
└── README.md    # Documentation & GitHub Pages setup
```

## How to Push to GitHub & Deploy on GitHub Pages

1. **Create a Repository on GitHub:**
   - Sign in to [GitHub](https://github.com/eshaanrazakhan08-cloud) and create a new public repository (e.g., `portfolio` or `eshaanrazakhan08-cloud.github.io`).
2. **Initialize Git & Push:**
   Open a terminal in the folder containing `index.html`, `style.css`, and `README.md`, then run:
   ```bash
   git init
   git add index.html style.css README.md
   git commit -m "Initial commit: Eshaan Raza Khan portfolio website"
   git branch -M main
   git remote add origin https://github.com/eshaanrazakhan08-cloud/YOUR_REPO_NAME.git
   git push -u origin main
   ```
3. **Publish with GitHub Pages:**
   - Go to your repository **Settings** > **Pages**.
   - Set **Source** to `Deploy from a branch`, choose `main` and `/ (root)`, and click **Save**.
   - Your portfolio will go live at `https://eshaanrazakhan08-cloud.github.io/YOUR_REPO_NAME/`.
