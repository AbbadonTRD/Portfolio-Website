<a href="https://tiago-cevallos.de"><img src=".github/assets/banner.webp" alt="tiago-cevallos.de, my personal portfolio" width="100%"></a>

<p align="center">
  <a href="https://tiago-cevallos.de"><b>Website</b></a> &nbsp;·&nbsp;
  <a href="#screenshots">Screenshots</a> &nbsp;·&nbsp;
  <a href="#adding-a-project">Adding a project</a> &nbsp;·&nbsp;
  <a href="#run-it-locally">Run it locally</a>
</p>

<br>

My personal portfolio. Where [tiago-carvalho.ch](https://tiago-carvalho.ch) is about my apprenticeship, this one is about everything I build on my own and for clients: websites, a pocket music player, a Windows app and the services in my home lab.

<br>

## Screenshots

<img src=".github/assets/screens.webp" alt="The portfolio on a desktop browser and on a phone" width="100%">

<br>

## What is inside

| Section | What it shows |
| --- | --- |
| Hero | Who I am, with a spotlight background |
| About | A bento grid: collaboration, time zones, my stack, a globe and what I am building |
| Projects | Every project with its image, stack and live link |
| Testimonials | What clients say |
| Experience | Roles and freelance work |
| Approach | How a project runs, in three phases |
| Contact | Social links and email |

<br>

## Adding a project

All content lives in `portfolio/data/index.ts`. A project is one entry in the `projects` array, with its image in `portfolio/public`:

```ts
{
  id: 15,
  title: "Project name",
  des: "One sentence about what it is.",
  img: "/project.webp",
  iconLists: ["/re.svg", "/ts.svg"],
  link: "https://example.com/",
  status: "completed", // or "in-progress"
}
```

<br>

## Built with

<table>
  <tr><td><sub>FRAMEWORK</sub></td><td>Next.js 14, React, TypeScript</td></tr>
  <tr><td><sub>3D</sub></td><td>Three.js, React Three Fiber</td></tr>
  <tr><td><sub>UI</sub></td><td>Tailwind CSS, Framer Motion, Aceternity-style components</td></tr>
</table>

<br>

## Run it locally

```bash
git clone https://github.com/AbbadonTRD/Portfolio-Website.git
cd Portfolio-Website/portfolio
npm ci
npm run dev
```

Then open `http://localhost:3000`.

<br>

<sub>Designed and built by <a href="https://github.com/AbbadonTRD">Tiago Cevallos</a> in Switzerland.</sub>
