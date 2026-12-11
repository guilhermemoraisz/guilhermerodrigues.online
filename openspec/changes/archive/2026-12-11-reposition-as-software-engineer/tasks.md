## 1. Preparação

- [x] 1.1 Executar `npm test` e `npm run test:e2e` antes das edições e registrar falhas já existentes.

## 2. Conteúdo

- [x] 2.1 Em `src/content/messages/pt.ts`, alterar `hero.role` para "Software Engineer", `experience.cit.role` para "Engenharia de Software" e os metadados conforme `design.md`.
- [x] 2.2 Em `src/content/messages/en.ts`, alterar `hero.role` para "Software Engineer", `experience.cit.role` para "Software Engineering" e os metadados conforme `design.md`.

## 3. Testes

- [x] 3.1 Em `src/content/portfolio.test.ts`, validar o novo título, a área exata da CI&T nos dois idiomas e a ausência de cargo nessa entrada; atualizar o nome do teste.
- [x] 3.2 Em `src/components/portfolio/portfolio-page.test.tsx`, atualizar o nome do teste que menciona full stack e internship.
- [x] 3.3 Em `tests/e2e/localization.spec.ts`, atualizar títulos, texto do topo e descrição esperados em `/pt` e `/en`.
- [x] 3.4 Em `tests/e2e/portfolio.spec.ts`, esperar "Software Engineer" no topo e "Engenharia de Software" na CI&T.

## 4. Documentação

- [x] 4.1 Em `README.md`, remover o posicionamento full stack da introdução e atualizar a regra sobre a CI&T para descrever a área sem atribuir cargo não confirmado.

## 5. Verificação

- [x] 5.1 Executar `npm run lint`, `npm run typecheck`, `npm test` e `npm run build`.
- [x] 5.2 Executar `npm run test:e2e` e comparar com o resultado de 1.1, sem falhas novas.
- [x] 5.3 Confirmar por busca que `src/` não contém os títulos anteriores como texto visível ou metadado.
