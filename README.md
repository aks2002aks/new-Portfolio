# Portfolio

My personal portfolio site: a single page with an introduction, skills, projects, experience and education, animated as you scroll.

Built with [Next.js 14](https://nextjs.org), TypeScript, [Tailwind CSS](https://tailwindcss.com) and [Framer Motion](https://www.framer.com/motion/).

## Run it

You need Node.js 18.17 or newer.

```bash
npm install
npm run dev
```

Then open http://localhost:3000.

## Change the content

The text lives in JSON files, so most updates need no code:

| Section | File |
|---|---|
| Projects | `src/components/home/projects/projectsDetails/data.json` |
| Experience | `src/components/home/experience/experienceDetails/data.json` |
| Education | `src/components/home/education/educationDetails/data.json` |

Images are in `public/`.
