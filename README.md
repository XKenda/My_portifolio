# Portfolio

My personal portfolio: a React single page covering who I am, my skills, selected projects, my learning journey and how to reach me.

**Live:** https://xkenda.github.io/My_portifolio/

### What works

- Sections for about, skills, projects, journey and contact, with scroll reveal.
- Project, skill and journey content kept in `src/data/portfolio.js`, so it is edited in one place.
- Contact form through EmailJS; it reports success only after the service accepts the message.
- Resume PDF served from the site itself.
- Respects the reduced-motion setting.

### Stack

- React 19 on Create React App
- Bootstrap 5 and react-bootstrap
- Font Awesome icons, react-multi-carousel, react-simple-typewriter
- EmailJS for the contact form
- GitHub Pages for hosting, published from `main` at the `/My_portifolio/` path

### Run it

```bash
npm install
npm start
```

Build with `npm run build`. The `homepage` field in `package.json` points at the Pages URL, so the build keeps working under that subpath.
