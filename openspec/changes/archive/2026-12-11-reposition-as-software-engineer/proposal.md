## Why

O portfólio passa a usar Software Engineer como posicionamento profissional. A experiência na CI&T descreve a área de atuação, sem informar cargo formal, para separar o posicionamento pessoal do vínculo com a empresa.

## What Changes

- O título do topo passa de "Desenvolvedor Full Stack" / "Full Stack Developer" para "Software Engineer" nos dois idiomas.
- A experiência na CI&T passa a exibir a área, "Engenharia de Software" / "Software Engineering", no lugar do cargo.
- O título da aba e a meta description, também usados em Open Graph e Twitter, acompanham o novo posicionamento.
- A regra sobre o cargo na CI&T passa a ser: descrever a área e não atribuir cargo formal não confirmado.
- O README e os testes passam a refletir a nova regra.

## Capabilities

### New Capabilities

Nenhuma.

### Modified Capabilities

- `portfolio-presentation`: o título profissional passa a ser Software Engineer, e a experiência na CI&T passa a identificar a área de atuação em vez do cargo.

## Impact

- Conteúdo: `src/content/messages/pt.ts` e `src/content/messages/en.ts`.
- Testes: `src/content/portfolio.test.ts`, `src/components/portfolio/portfolio-page.test.tsx`, `tests/e2e/localization.spec.ts` e `tests/e2e/portfolio.spec.ts`.
- Documentação: `README.md`.
- Sem mudança em componentes, tipos, rotas, dependências ou no currículo em PDF.
