# Tyler Cox | Software engineering portfolio

Explore my full-stack and backend projects, from a motorcycle shop’s inventory system to a nutrition app for web and iOS. I built this site with Next.js and TypeScript.

[Visit the portfolio](https://tylercox.dev) · [Browse projects](https://tylercox.dev/work) · [View résumé](https://tylercox.dev/resume)

## Selected work

- [JJC’s Vintage Bikes](https://tylercox.dev/work/jjcs-vintage-bikes) covers storefront inventory and how the owner handles buyer offers.
- [MacroMesh](https://tylercox.dev/work/macromesh) follows a meal from a text description through review and saving.
- [IncidentOps](https://tylercox.dev/work/incidentops) shows how analysts investigate login patterns and document cases.

I graduate from Ohio State in May 2027. I’m available for part-time work in January 2027 and full-time work in May 2027.

## Development

Use Node.js 22.12+ and npm:

```sh
npm ci
npm run dev
npm test
npm run lint
npx tsc --noEmit
npm run build
npm run start
```

Tests verify factual content, project links, the approved PDF checksum and scheduling behavior. Desktop/mobile browser review checks navigation, screenshot switching and scheduling interactions without Playwright.

## Content and release

`src/app/page.tsx` contains the homepage; `content.ts` holds detailed resume content. `globals.css` defines the editorial layout. Small client components handle navigation, screenshot selection and the scheduling sketch. Site metadata and social sharing artwork live in `layout.tsx` and `opengraph-image.tsx`.

See [screenshot provenance](public/assets/incidentops/PROVENANCE.md) and [design notes](DESIGN.md).

Historical HTML and resume-generation files remain in the repository. The active site uses `src/app` and the approved PDF in `public`; do not regenerate the approved PDF from historical sources. Deployment uses the existing Vercel project.
