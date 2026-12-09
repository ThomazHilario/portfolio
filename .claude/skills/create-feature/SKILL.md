---
name: create-feature
description: Use quando o usuário pedir para criar, adicionar ou implementar uma feature, seção, página ou componente neste portfólio.
---

# Criar uma feature

## Objetivo

Entregar uma mudança pequena e completa, preservar o estado preexistente do workspace e validar o comportamento antes de concluir.

1. **Preparar o contexto.**
   - Leia `AGENTS.md`.
   - Registre o baseline do Git na conversa (não em arquivos do repositório): `git status --short`, `git diff`, `git diff --cached` e `git ls-files --others --exclude-standard`. Isso separa seu trabalho do que já estava no workspace.
   - Preserve mudanças staged, unstaged e untracked preexistentes. Nunca faça staging, commit, stash, reset ou checkout.
   - Leia os arquivos relevantes e os padrões existentes (componentes, estilos, helpers, fonte de conteúdo).

2. **Esclarecer apenas o necessário.**
   - Se houver ambiguidade em uma decisão de produto, design ou conteúdo que mude o resultado, faça uma pergunta objetiva (com opções e sua recomendação) antes de implementar. Caso contrário, assuma o mais razoável e registre a suposição.
   - Pergunte também antes de adicionar dependências, alterar configuração de build/deploy, apagar arquivos ou mexer fora do escopo pedido.
   - Respeite limites do pedido: se o usuário quiser só um plano, entregue o plano; se quiser só uma revisão, use `code-review`. Não implemente nesses casos.

3. **Planejar.**
   - Faça um plano curto e proporcional: arquivos a alterar, abordagem e como validar. Em mudanças pequenas, uma frase basta.
   - Para trabalho com Next.js, leia antes o guia correspondente em `node_modules/next/dist/docs/`.

4. **Implementar.**
   - Escreva a menor solução completa, reutilizando componentes, helpers, estilos e convenções atuais.
   - Evite refatorações ou ajustes sem relação com a feature.
   - Em UI, trate acessibilidade (semântica, foco, `alt`, contraste) e responsividade desde o início.
   - Se precisar editar um arquivo com mudanças preexistentes, altere só o necessário e preserve o restante.

5. **Validar.**
   - Consulte os scripts de `package.json` e rode os pertinentes (lint, typecheck, testes, build). Não invente comandos que o projeto não oferece.
   - Para mudanças visuais, se possível suba o servidor de desenvolvimento e confira a página afetada (mobile e desktop, e tema claro/escuro se existir).
   - Corrija falhas causadas por você. Para falhas que pareçam preexistentes, reporte sem corrigir e sem usar stash/checkout para comparar.
   - Informe qualquer validação que não pôde ser executada.

6. **Revisar (sempre antes de concluir).**
   - Execute o fluxo de `.claude/skills/code-review/SKILL.md` no modo "chamado por `create-feature`", fornecendo o baseline, a lista de arquivos alterados e os arquivos novos untracked.
   - Se a ferramenta oferecer invocação de skills, invoque `code-review`; se oferecer subagentes, prefira um com contexto limpo para uma revisão mais independente. Caso contrário, leia o arquivo e siga as instruções.
   - Não faça `git add` para viabilizar a revisão.

7. **Corrigir e repetir.**
   - Corrija os achados que pertençam à feature (Crítica, Alta e Média obrigatoriamente; Baixa a seu critério), rode as validações de novo e repita a revisão.
   - Faça no máximo 3 rodadas. Se algo persistir ou não puder ser corrigido com segurança, reporte claramente.
   - Se discordar de um achado, explique com evidência em vez de ignorá-lo. Achados preexistentes ou fora do escopo: reporte, não corrija.

8. **Concluir.** Resuma de forma curta:
   - O que foi alterado (arquivos) e as suposições feitas.
   - Comandos executados e seus resultados.
   - Resultado do review: achados corrigidos e pendentes.
   - Validações não executadas e o motivo.

   Não declare sucesso se alguma verificação falhou e não faça commit.
