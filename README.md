# Simon Blurton, Frontend Software Engineer

I build React and TypeScript applications, and I have 4+ years of commercial experience with point-of-sale and payment workflows, internal operations consoles and CMS platforms. I was promoted to Senior Software Developer within six months of my first development role.

Before software I was a private chef on superyachts. That is why my main project is a rota app for restaurants.

## Rota Ready

**Weekly staff rotas for UK pubs and restaurants.** Owners build and publish the week, and staff confirm their shifts from a private link, with no app or login.

[![Rota Ready's weekly rota for a kitchen, with each shift and the staff member's answer](https://raw.githubusercontent.com/sjblurton/rota-ready/main/docs/images/rota-grid.webp)](https://rotaready.dev)

**[Live demo](https://rotaready.dev)** · **[How it's built](https://sjblurton.github.io/rota-ready/)** · **[Code](https://github.com/sjblurton/rota-ready)** · **[API docs](https://rotaready.dev/api/docs)**

The demo runs on free hosting, so the first load can take about a minute.

- **Full stack.** React 19, TypeScript, TanStack Query and Router, Tailwind CSS and shadcn/ui, with Express 5, Prisma and PostgreSQL behind it.
- **Draft with AI.** Claude proposes shifts through a typed tool call. The server checks each one against six hard rules, such as availability, maximum hours and clashes, before it saves anything. No email address or phone number goes into the prompt. It is switched off on the live demo.
- **Safe database changes.** Every migration is linted, and CI runs the deployed API's tests against new migrations before they ship.
- **Tested for real.** API tests run against a real PostgreSQL database, and Playwright runs the main user journeys in a browser.
- **AI-first, human-verified.** Agents write the code from small, specified tickets. I check every change in the browser, review it and merge it. That is nearly 700 merged pull requests so far. [How I work with AI agents](https://sjblurton.github.io/rota-ready/docs/how-its-built/how-i-work-with-ai-agents.html) says more.

## Experience

- **Retail Express**, Frontend Software Engineer, July 2026 to now. Moving the front end from Ruby on Rails to a React 19 and TypeScript monorepo.
- **Optix**, Frontend Developer, 2024 to 2026. Point-of-sale and practice-management software for opticians, including card payments and NHS vouchers.
- **Connexin**, Software Developer, then Senior Software Developer, 2022 to 2024. A component-driven CMS, billing systems and a testing culture built from a low base.

## Tech

- **Frontend:** React, TypeScript, Next.js, Tailwind CSS, shadcn/ui, Material UI, Chakra UI
- **State, data and forms:** TanStack Query, TanStack Router, Zustand, Apollo GraphQL, React Hook Form, Zod
- **Testing:** Vitest, Testing Library, Playwright, Cypress, Storybook
- **Backend:** Node.js, Express, PostgreSQL, Prisma, Supabase, Claude API, GitHub Actions

## Away from the keyboard

I have been a rock climbing guide in Mexico, a divemaster in the Philippines, and a deckhand and chef on Sea Shepherd's marine conservation campaigns. I have visited more than 90 countries.

## Contact

[LinkedIn](https://linkedin.com/in/simon-blurton)

<img alt="Simon Blurton's GitHub stats" src="https://github-readme-stats.vercel.app/api?username=sjblurton&show_icons=true&hide_border=true&theme=dark" />
