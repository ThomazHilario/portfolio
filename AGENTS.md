<!-- BEGIN:nextjs-agent-rules -->

# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

## Contexto do projeto

Este repositório contém o portfólio pessoal de Thomaz Alves. É uma aplicação Next.js 16 com App Router, React 19 e TypeScript em modo estrito. A interface e os textos voltados ao usuário são em português brasileiro.

## Arquitetura e estrutura de pastas

- `app/`: rotas e layout do App Router. `app/page.tsx` delega a página inicial para `Templates/Home`.
- `Templates/`: composição das páginas e das áreas do produto. A página inicial e suas seções ficam em `Templates/Home/`.
- `Components/`: componentes reutilizáveis, organizados em `Commons/`, `Icons/`, `Transitions/`, `UI/` e `Utils/`.
- `Config/`: configuração compartilhada, incluindo leitura de variáveis públicas em `Config/env.ts` e conteúdo/configuração em `Config/settings.ts`.
- `Utils/`: funções e hooks reutilizáveis que não pertencem a uma seção específica.
- `styles/`: estilos globais e exports relacionados a estilos.
- `public/`: imagens, ícones e outros arquivos estáticos; arquivos do currículo ficam em `public/assets/`.
- Arquivos `index.ts` existentes servem como barrels. Reutilize-os ao seguir os padrões de importação atuais, sem criar barrels novos por padrão.
- O alias `@/*` aponta para a raiz do repositório, conforme `tsconfig.json`.

Mantenha essa descrição alinhada à estrutura real quando a arquitetura mudar. Leia os arquivos próximos e siga os padrões locais antes de decidir onde colocar uma mudança.

## Padrões de desenvolvimento

- Faça mudanças pequenas e relacionadas à solicitação; preserve alterações preexistentes e não reverta trabalho alheio.
- Use TypeScript estrito e tipos explícitos adequados. Prefira os componentes, helpers, estilos e dependências já existentes a duplicar abstrações.
- Para trabalho com Next.js, consulte primeiro o guia relevante em `node_modules/next/dist/docs/`, conforme a regra gerenciada acima. Não presuma que APIs ou convenções de versões anteriores continuam válidas.
- Mantenha componentes interativos acessíveis e responsivos e siga os padrões visuais já usados no projeto.
- Não adicione dependências, variáveis de ambiente ou novos padrões arquiteturais sem necessidade. Tudo sob `NEXT_PUBLIC_` é exposto ao cliente; nunca coloque segredos nessas variáveis. Não leia, revele ou inclua valores secretos de arquivos `.env`.
- Não faça `git add`, commit, reset ou outras alterações no índice/histórico Git sem pedido explícito. Trabalhe apenas nas mudanças necessárias e preserve alterações staged, unstaged e arquivos não rastreados preexistentes.
- Se a solicitação exigir uma decisão de produto ou houver ambiguidade que altere comportamento, peça esclarecimento; para tarefas que pedem somente planejamento ou revisão, não implemente mudanças.

## Comandos e validação

Os scripts relevantes definidos em `package.json` são:

- `npm run dev`: iniciar o servidor de desenvolvimento.
- `npm run lint`: executar ESLint.
- `npm run validate:typecheck`: executar a verificação de tipos TypeScript.
- `npm run build`: validar o build de produção.

Não há um script de testes configurado atualmente. Não afirme que testes foram executados se não foram; quando uma mudança alterar comportamento, procure testes existentes e acrescente/execute testes focados se houver infraestrutura adequada. Execute as verificações pertinentes à mudança e reporte claramente qualquer falha ou limitação.

## Assistentes e skills

- Este arquivo é a fonte comum de contexto e regras do projeto. Consulte-o antes de mudanças relevantes, mesmo quando uma ferramenta também carregar instruções nativas.
- As skills compartilhadas ficam em `.claude/skills/` e devem seguir o padrão Agent Skills com `SKILL.md`.
- `create-feature` planeja, implementa, valida e realiza uma revisão da própria feature antes de concluir. `code-review`, quando pedido isoladamente, analisa somente mudanças staged; no fluxo de `create-feature`, também pode analisar o diff unstaged da feature. Nenhum desses fluxos deve fazer staging automaticamente.
- `skill-creator` deve manter novas skills portáveis e salvá-las no diretório compartilhado acima.
- Não crie integrações de runtime, hooks ou MCP como parte de uma mudança de feature, a menos que isso seja solicitado explicitamente.
