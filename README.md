# Plataforma ONG — Entrega Final

Este repositório contém a entrega final do projeto: uma SPA simples com foco em **controle de versão (Git/GitHub)**, **acessibilidade (WCAG 2.1 AA)**, **otimização para produção** e **documentação técnica**.

## O que está incluso (conteúdo do ZIP)
- Código fonte (HTML, CSS, JS)
- Versões minificadas (`css/styles.min.css`, `js/app.min.js`)
- Documentação técnica e artefatos de versionamento (em `docs/` e arquivos raiz)
- Arquivos simulando histórico de commits, pull requests, issues, milestones e releases (veja `GIT_HISTORY.md`, `PULL_REQUESTS.md`, `ISSUES.md`, `MILESTONES.md`, `RELEASES.md`)

---

## Como revisar / usar localmente

1. Extraia o ZIP.
2. Abra `index.html` no navegador (funciona sem backend).
3. Para um fluxo de produção real, siga as etapas em `BUILD.md`.

---

## Conformidade com as especificações

### Controle de Versão (Git/GitHub)
- Estratégia recomendada: **GitFlow** (branches `main`, `develop`, `feature/*`, `release/*`, `hotfix/*`).
- Exemplo de histórico e commits semânticos em `GIT_HISTORY.md`.
- Modelos de Pull Requests em `PULL_REQUESTS.md`.

### Acessibilidade (WCAG 2.1 AA)
- Skip-link, landmarks (`role="banner"`, `role="navigation"`, `role="main"`, `role="contentinfo"`).
- Navegação por teclado (tabindex, key bindings).
- Alternância de alto contraste e modo escuro.
- Uso de `aria-*` e `aria-live` para atualizações dinâmicas.
- Checklist e evidências em `ACCESSIBILITY.md`.

### Otimização para Produção
- CSS e JS minificados e inclusos (`*.min.*`).
- Recomendações para compressão de imagens e minificação no `BUILD.md`.

---

## Entrega (o que você deve subir no GitHub)
1. Crie o repositório e suba os arquivos.
2. Recrie o histórico de commits localmente (modelo em `GIT_HISTORY.md`) — se preferir, há instruções para importar como `git fast-import`.
3. Use as templates de PRs e Issues para documentar processos no GitHub.

--- 
