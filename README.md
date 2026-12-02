# aaronmullan.com

My personal portfolio site: a single-page Next.js app that presents my background, client work and side projects.

**Live site:** [aaronmullan.com](https://aaronmullan.com)

![Screenshot of aaronmullan.com](public/aaronmullandotcom-screenshot.png)

## Features

- **Hero and About sections** introducing my move from touring audio engineer to software developer.
- **Professional work case studies** (Frameflow, First Place Supply, Distributor Wire & Cable, Sprinklr), each written as problem / solution / result with a screenshot and a link to the live site.
- **Side project cards** with "Visit Site" and "View Code" links.
- **Tech logo bar** that moves position between mobile and desktop layouts.
- **Scroll-triggered animations**: cards and case studies fade or slide in as they enter the viewport.
- **Open Graph and Twitter card metadata** so links to the site get a proper preview image.

## Technical highlights

- **Content lives in data files.** Case studies come from `data/websitesData.js` and project cards from `data/projectsData.js`. Adding a project means adding an object, not writing markup.
- **Reusable section components.** `ContentBlock` renders every case study and takes a `reverse` prop to alternate image/text sides, so the page zig-zags without duplicated layout code.
- **Viewport-aware animation.** `react-intersection-observer` (`useInView` with `triggerOnce`) adds animation classes only when an element scrolls into view, keeping effects to a single run per element.
- **Tailwind CSS v4 theme tokens.** A Monokai-inspired palette, shadows and font stacks are defined once in `@theme` in `app/globals.css`, along with custom keyframe animations.
- **Optimized fonts and images.** `next/font` self-hosts Roboto Flex and Space Mono via CSS variables, and `next/image` handles all screenshots and logos.

## Tech stack

- [Next.js 15](https://nextjs.org) (App Router) with React 19
- TypeScript
- [Tailwind CSS v4](https://tailwindcss.com)
- react-intersection-observer
- ESLint and Prettier (with `prettier-plugin-tailwindcss`)

## Project structure

```
app/          Root layout (metadata, fonts) and the single page
containers/   Page sections: Hero, About, Websites, Projects, Logos, Footer
components/   Reusable UI: Card, Cardgrid, ContentBlock, Headline, LogoBar, Container
data/         Case study and project content
public/       Screenshots, logos and Open Graph image
```

## Running locally

Requires Node.js 18.18+ and Yarn. No environment variables are needed.

```bash
git clone https://github.com/AaronMullan/portfolio-next.git
cd portfolio-next
yarn install
yarn dev
```

Then open [http://localhost:3000](http://localhost:3000).

Other scripts:

```bash
yarn build   # production build
yarn start   # serve the production build
yarn lint    # run ESLint
```
