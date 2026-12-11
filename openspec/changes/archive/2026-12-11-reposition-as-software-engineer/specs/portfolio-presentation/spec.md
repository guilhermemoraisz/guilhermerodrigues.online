## MODIFIED Requirements

### Requirement: Single-page professional narrative
O portfólio SHALL apresentar, em uma página por idioma, nome, título Software Engineer, resumo, experiências, formação e contato, sem foto ou dependência de páginas de casos. O título da página e a descrição nos metadados SHALL usar o mesmo posicionamento.

#### Scenario: Recruiter reads the portfolio
- **WHEN** um visitante abre uma versão localizada
- **THEN** encontra Guilherme Rodrigues, posicionamento Software Engineer, atuação na CI&T para um cliente do setor automotivo e experiências completas sem precisar abrir detalhes em outra página

#### Scenario: Page metadata is read
- **WHEN** um buscador ou rede social lê os metadados de `/pt` ou `/en`
- **THEN** o título é "Guilherme Rodrigues — Software Engineer" e a descrição apresenta a atuação em Engenharia de Software na CI&T no idioma da página

### Requirement: Accurate professional experience
O conteúdo SHALL identificar a atuação na CI&T desde abril de 2026 pela área, "Engenharia de Software" em português e "Software Engineering" em inglês, agrupar bootcamp e atuação para um cliente do setor automotivo nesse vínculo e apresentar Screen Network como trabalho remunerado de janeiro de 2018 a janeiro de 2019. MUST NOT atribuir à CI&T um cargo formal não confirmado, incluindo Software Engineer. MUST distinguir responsabilidades de resultados comprovados e não inventar métricas, projetos ou garantias de segurança. O cliente MUST permanecer anônimo nos textos, metadados e dados serializados da aplicação nos dois idiomas.

#### Scenario: Automotive client remains anonymous
- **WHEN** o visitante acessa qualquer idioma ou seus metadados
- **THEN** o cliente é descrito como cliente do setor automotivo, sem seu nome nem chaves internas que o identifiquem nos dados da aplicação

#### Scenario: CI&T experience is presented
- **WHEN** o visitante lê a experiência da CI&T
- **THEN** encontra a área de Engenharia de Software, sistema de feedbacks com React/Spring/Nginx e atuação atual com Angular, migração de telas, padrões e validação de testes
- **AND** a participação com ferramentas de segurança não é apresentada como especialização comprovada

#### Scenario: CI&T entry does not claim a job title
- **WHEN** o visitante lê a linha de atuação da CI&T em qualquer idioma
- **THEN** encontra somente a área, sem cargo ou nível

#### Scenario: Earlier paid experience is presented
- **WHEN** o visitante lê Screen Network
- **THEN** encontra desenvolvimento remunerado em JavaScript/discord.js para comunidade Discord/Minecraft, período correto, moderação e mecânicas de progressão e recompensas

#### Scenario: Security contribution is described
- **WHEN** a contribuição de acesso por token é mencionada
- **THEN** o texto descreve substituição do e-mail explícito na URL por token processado no backend, sem afirmar algoritmo criptográfico confirmado nem exposição impossível
