## Context

Os textos visíveis e os metadados vêm de `src/content/messages/{pt,en}.ts`. `hero.role` alimenta o topo, `experience.cit.role` alimenta a linha abaixo de "CI&T", e `metadata.title` e `metadata.description` alimentam a aba, Open Graph e Twitter. A especificação, o README e os testes fixam esses textos e precisam acompanhar a mudança.

## Goals / Non-Goals

**Goals:**

- Apresentar Software Engineer como posicionamento profissional nos dois idiomas.
- Descrever a atuação na CI&T pela área, sem nível nem cargo.
- Manter especificação, README e testes coerentes com o conteúdo.

**Non-Goals:**

- Afirmar que Software Engineer é o cargo ocupado na CI&T.
- Alterar períodos, parágrafos das experiências, Screen Network, layout ou currículo em PDF.
- Reescrever mudanças arquivadas em `openspec/changes/archive`.

## Decisions

### Área no lugar do cargo na CI&T

Exibir "Engenharia de Software" / "Software Engineering". Alternativas descartadas:

- "Software Engineer" na entrada da CI&T: atribuiria ao vínculo um cargo formal não confirmado.
- Manter o cargo na entrada e mudar só o topo: mantém o foco no cargo, e não na área e nas contribuições.

### "Software Engineer" em inglês nas duas versões

O termo é usado no mercado brasileiro e foi o escolhido por Guilherme. A área na CI&T continua traduzida, porque é uma descrição e não um título.

### Textos dos metadados

| Campo | PT | EN |
|---|---|---|
| `title` | Guilherme Rodrigues — Software Engineer | Guilherme Rodrigues — Software Engineer |
| `description` | Software Engineer atuando em Engenharia de Software na CI&T, em um projeto para um cliente do setor automotivo. Experiência, formação e contato. | Software engineer working in Software Engineering at CI&T, on a project for a client in the automotive industry. Experience, education, and contact. |

A descrição separa o posicionamento pessoal da área de atuação na empresa.

### Manter a chave `experience.cit.role`

A chave também existe em Screen Network e é consumida pelo mesmo padrão de componente. Renomear só a da CI&T ampliaria a mudança sem efeito para o visitante.

## Risks / Trade-offs

- [Visitante conclui que Software Engineer é o cargo na CI&T] → A entrada mostra apenas a área, e a especificação proíbe atribuir o cargo.
- [O currículo em PDF mantém "FullStack Developer" e diverge do site] → Fora do escopo; atualizar o PDF separadamente.
- [`tests/e2e/portfolio.spec.ts` espera zero links de currículo, mas o currículo foi restaurado] → Divergência anterior a esta mudança. Registrar o resultado da suíte antes da edição para não confundir as causas.
- [O cargo formal precisa ser exibido no futuro] → Uma nova mudança pode incluir o cargo confirmado com suas datas.
