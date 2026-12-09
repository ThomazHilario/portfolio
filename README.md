This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

## Instruções para assistentes de IA

As regras e o mapa da arquitetura do projeto estão centralizados em [`AGENTS.md`](./AGENTS.md). Leia esse arquivo antes de implementar mudanças. O `CLAUDE.md` inclui essas mesmas regras; o GitHub Copilot e o Cursor possuem pontos de entrada curtos em `.github/copilot-instructions.md` e `.cursor/rules/project-context.mdc`.

As skills seguem o padrão Agent Skills e ficam em `.claude/skills/`, um local compartilhado reconhecido pelas integrações suportadas do Copilot, Cursor e Claude Code:

- `create-feature`: planeja, implementa, valida e revisa a feature antes de concluir.
- `code-review`: revisa mudanças staged quando acionada isoladamente; no fluxo de `create-feature`, também revisa alterações staged e unstaged da feature.
- `skill-creator`: orienta a criação de novas skills portáveis.
- `diagnose-build-deploy`: investiga erros de código, compilação, build, execução e deploy, explica a causa e orienta ou aplica uma correção segura.

Nenhuma dessas skills faz staging ou commit automaticamente. A disponibilidade e a forma de invocar skills podem variar conforme a versão e o modo de cada ferramenta.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
