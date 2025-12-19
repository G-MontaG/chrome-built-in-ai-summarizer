# Project context

- Build a Chrome built-in AI summarizer UI using React + TypeScript with Vite.
- Package manager: npm (package-lock committed); prefer npm scripts over globals.
- Styling: Tailwind CSS is the default; avoid bespoke CSS except for Tailwind layers/utilities.

# Setup and commands

- Install deps: `npm install`.
- Dev server: `npm run dev` (Vite).
- Lint: `npm run lint`.
- Build: `npm run build`; preview with `npm run preview`.

# Coding guidelines

- Use TypeScript types/interfaces; keep components function-based.
- Keep Vite/React defaults (HMR, fast refresh); do not add custom tooling unless necessary.
- Favor small, focused components; co-locate styles with components via Tailwind utilities.
- Maintain accessibility (aria labels, semantic elements) and mobile-first responsive layouts.
