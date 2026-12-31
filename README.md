# Hadi ZareZadeh — Portfolio

Personal portfolio of a computer science graduate and freelance software engineer working in full-stack development, Python, automation and applied AI.

**Live site:** https://hadizarezadeh.github.io/portfolio/

**Resume:** [Download the current PDF](https://hadizarezadeh.github.io/portfolio/Hadi_ZareZadeh_Resume.pdf)

## Pages

- **Home**: short introduction and links
- **About**: summary, skills, education, teaching and research, languages
- **My Story**: how I got into programming, from age 9 until today
- **Projects**: Academy ZareZadeh, LyndaKade, Open Huddle, Pentago, machine learning experiments, Persian number normalization, algorithms and other projects
- **Contact**: email, LinkedIn, GitHub

## Tech

Vue 3, Vite, Vue Router, Tailwind CSS, Heroicons. Published through GitHub Pages using a GitHub Actions workflow.

## Run locally

```bash
npm install
npm run dev
```

## Build and deploy

```bash
npm ci
npm run build
```

Push changes to `main` for the validation build. To publish, open **Actions → Build and deploy portfolio → Run workflow**, select `main`, and run it. The workflow builds the `dist` output, checks the required files and deploys to the `github-pages` environment. GitHub Pages uses **GitHub Actions** as its publishing source. The previous `gh-pages` branch and local deployment command are retained as a fallback; they are not the current publishing source.

`vite.config.js` sets `base: "/portfolio/"`, so the site must live at `/portfolio/`.
`public/404.html` and the script in `index.html` make direct links such as `/portfolio/about` work on GitHub Pages.

## Contact

- Email: HadiZareZadeh00@gmail.com
- LinkedIn: https://www.linkedin.com/in/hadi-zare-zadeh
- GitHub: https://github.com/HadiZareZadeh

## License

MIT
