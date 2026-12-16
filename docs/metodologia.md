# Metodologia — SprintPilot AI

## 1. Abordagem

O SprintPilot AI será desenvolvido como um experimento prático de Engenharia de Prompt aplicado ao planejamento de sprints.

A abordagem consiste em definir instruções para um agente de Inteligência Artificial Generativa, fornecer um backlog de teste e avaliar se as recomendações produzidas respeitam os critérios de negócio e as restrições estabelecidas.

A ferramenta utilizada inicialmente será o Google Gemini.

## 2. Etapas do experimento

### Etapa 1 — Definição do papel do agente

Estabelecer a identidade do agente, o contexto da equipe, a capacidade da sprint, as informações recebidas e as entregas esperadas.

### Etapa 2 — Definição dos critérios de decisão

Documentar as categorias de classificação, os critérios de urgência e impacto, a ordem de priorização, os critérios de desempate e os limites de atuação.

### Etapa 3 — Construção do prompt

Consolidar as instruções em um único prompt, incluindo regras de seleção, tratamento de dependências, capacidade disponível e informações incompletas.

### Etapa 4 — Preparação do backlog de teste

Criar um backlog simulado com demandas de desenvolvimento e manutenção de sistemas fiscais.

O conjunto de teste deverá contemplar situações como:

- Item sem estimativa.
- Item com dependência de outra atividade.
- Item com estimativa elevada.
- Demandas com diferentes níveis de urgência e impacto.
- Itens que não cabem na capacidade disponível.

### Etapa 5 — Execução do agente

Submeter o prompt e o backlog ao Google Gemini para obter uma recomendação de planejamento da sprint.

### Etapa 6 — Avaliação dos resultados

Analisar a resposta considerando os seguintes critérios:

- **Aderência às instruções:** cumprimento das regras definidas no prompt.
- **Priorização:** coerência na aplicação dos critérios de negócio.
- **Capacidade:** respeito ao limite de pontos da sprint.
- **Dependências:** respeito à sequência necessária entre atividades.
- **Tratamento de lacunas:** identificação de itens sem estimativa ou descrição suficiente.
- **Justificativas:** clareza e fundamentação das decisões.
- **Consistência:** ausência de contradições entre classificação, seleção e justificativas.

### Etapa 7 — Refinamento

Identificar falhas, ambiguidades e comportamentos inadequados na resposta.

A partir dos resultados, ajustar as instruções do agente e executar novos testes para verificar a evolução da qualidade das recomendações.

### Etapa 8 — Documentação

Registrar o prompt utilizado, o backlog de teste, o planejamento gerado e a avaliação dos resultados.

## 3. Critérios de qualidade

A avaliação do agente será baseada em evidências observáveis na resposta.

| Critério | Resultado esperado |
|---|---|
| Capacidade da sprint | Não ultrapassar 20 pontos |
| Estimativas ausentes | Separar itens para refinamento |
| Dependências | Respeitar a sequência das atividades |
| Priorização | Aplicar os critérios definidos |
| Justificativas | Explicar as decisões com base nas regras |
| Itens não selecionados | Informar os motivos da exclusão |
| Informações insuficientes | Apontar as lacunas sem inventar dados |

## 4. Premissas e limitações

- O backlog utilizado será simulado para fins de experimentação.
- As recomendações serão produzidas com base nas informações fornecidas.
- A IA não terá acesso ao histórico real de produtividade da equipe.
- As estimativas serão consideradas dados de entrada, não previsões produzidas pelo agente.
- A avaliação será qualitativa e baseada no cumprimento das regras estabelecidas.
- O planejamento final deverá ser validado pelos responsáveis pela equipe.

## 5. Resultado da metodologia

Ao final do experimento, será possível avaliar se um agente baseado em Engenharia de Prompt consegue transformar um backlog em uma proposta estruturada de planejamento de sprint, respeitando capacidade, prioridades, dependências e limitações das informações disponíveis.

O experimento também permitirá identificar oportunidades de melhoria na construção de agentes de IA aplicados à gestão de projetos e processos de tecnologia.