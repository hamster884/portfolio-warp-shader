# Portfolio Warp Shader

Minimal React, TypeScript, Tailwind CSS, and shadcn-style project structure.

- Component path: `components/ui`
- Styles path: `src/index.css`
- Demo entry: `demo.tsx`

This project already uses the shadcn default-style layout through `components.json`.
Keeping reusable UI in `components/ui` matters because shadcn CLI installs and
updates UI components there by default when `ui` is aliased to `@/components/ui`.

## Commands

```bash
npm install
npm run dev
```

The shader component lives at `components/ui/wrap-shader.tsx`.
`@paper-design/shaders-react` is pinned because Paper recommends pinning 0.0.x versions.

If starting from an empty project instead, create the same base with:

```bash
npm create vite@latest . -- --template react-ts
npx shadcn@latest init
npm install @paper-design/shaders-react
```
