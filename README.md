# Abdul Wasay · Portfolio

[Visit the live portfolio](https://my-portfolio-self-delta-58.vercel.app/) · [Download my résumé](public/Abdul-Wasay-CV.pdf) · [GitHub profile](https://github.com/AbdulWasay0)

A personal portfolio presenting my computer vision research, software projects, internship experience and academic achievements. Built with Next.js, React, TypeScript, Tailwind CSS and Framer Motion.

## Selected work

| Project | Focus |
| --- | --- |
| AI Lens | Object detection, OCR, depth estimation and spoken guidance for visually impaired users |
| AI OCR Reader | Extracting text from images with EasyOCR and OpenCV |
| Football Analysis | Player tracking, event detection and transfer fee prediction |
| Solar Pakistan | A retrieval-augmented assistant for solar energy questions |
| PixelStudio | Digital image processing |
| TaskFlow | Database-backed task management |

The site also includes research details, technical skills, education, contact links and a certificate viewer covering the IEEE innovation challenge and internship work.

## Run locally

Use Node.js 22 LTS and npm with the included lockfile. Run these commands from the project root.

```bash
npm ci
npm run dev
```

Open [localhost:3000](http://localhost:3000). For a production check, stop the development server and run `npm run lint`, `npm run build` and `npm run start` in sequence.

## Updating the portfolio

| Location | What to edit |
| --- | --- |
| [app/page.tsx](app/page.tsx) | Project cards, research, skills, achievements, navigation and contact details |
| [app/layout.tsx](app/layout.tsx) | Document layout and site metadata |
| [app/globals.css](app/globals.css) | Global styling and theme |
| [public](public/) | Project images, certificates and downloadable résumé |

Keep file names and letter casing consistent with the references in `app/page.tsx`. The résumé link points to `public/Abdul-Wasay-CV.pdf`. After replacing assets, check the mobile layout, project links, full-size certificates and résumé download.
