# yolyyin.github.io

Personal academic homepage of Tingyun Yin (PhD student, KTH). Plain static HTML/CSS, no build step.

## Structure

```
index.html            main page (About, News, Research, Projects, Education)
blog/index.html       notes index
assets/css/style.css  styles
assets/img/           avatar + favicon (replace avatar.svg with a photo, e.g. avatar.jpg)
.nojekyll             tells GitHub Pages to serve files as-is
```

## Preview locally

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

## Deploy on GitHub Pages

1. Create a public repo named exactly `yolyyin.github.io`.
2. Push this folder to its `main` branch:
   ```bash
   git init && git add . && git commit -m "Initial homepage"
   git branch -M main
   git remote add origin git@github.com:yolyyin/yolyyin.github.io.git
   git push -u origin main
   ```
3. In the repo: Settings → Pages → Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
4. The site will be live at https://yolyyin.github.io within a minute or two.
