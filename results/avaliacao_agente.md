# Avaliação do Agente — SprintPilot AI

## 1. Identificação do experimento

| Informação | Descrição |
|---|---|
| Projeto | SprintPilot AI |
| Agente | Agente Inteligente de Planejamento e Priorização de Sprints |
| Modelo utilizado | Google Gemini |
| Versões avaliadas | V1, V2 e V3 |
| Duração da sprint | 2 semanas |
| Capacidade disponível | 20 pontos |
| Itens analisados | 10 |
| Backlog | `examples/backlog_teste.md` |
| Execuções | Três execuções experimentais |

## 2. Objetivo da avaliação

Avaliar a capacidade do agente de analisar um backlog de demandas fiscais, classificar os itens, identificar dependências, estabelecer prioridades e recomendar uma composição de sprint respeitando os critérios definidos no prompt.

O experimento também busca verificar como o refinamento das instruções influencia a consistência, a transparência e a qualidade das recomendações produzidas pelo modelo.

## 3. Resultados das execuções experimentais

### 3.1. Primeira execução — V1

**Prompt utilizado:** `prompts/agente_planejamento_sprint.md`

O agente selecionou os seguintes itens:

| Posição | ID | Demanda | Estimativa |
|---|---|---|---:|
| 1 | B02 | Adequação do motor tributário para IBS/CBS | 18 |
| 2 | B05 | Melhoria nas mensagens de validação XML | 2 |
| | **Total** | | **20 pontos** |

**Capacidade utilizada:** 100%.

**Capacidade restante:** 0 pontos.

O agente identificou corretamente a dependência entre B03 e B02 e direcionou B09 para refinamento devido à ausência de estimativa.

**Avaliação da execução:**

O planejamento respeitou a capacidade disponível e as regras de dependência. Entretanto, o agente classificou B02 como demanda de urgência alta e impacto alto, associando a adequação ao IBS/CBS a um risco legal e de conformidade não explicitamente confirmado no backlog.

Como consequência, B01, que comprometia a importação de documentos fiscais válidos, ficou fora da sprint.

**Principais oportunidades de melhoria:**
- Diferenciar riscos confirmados de riscos potenciais.
- Evitar presumir urgência regulatória apenas pela menção à Reforma Tributária.
- Diferenciar adequações em funcionalidades existentes de novas funcionalidades.
- Explicitar as premissas utilizadas na priorização.

### 3.2. Segunda execução — V2

**Prompt utilizado:** `prompts/agente_planejamento_sprint_v2.md`

O agente selecionou os seguintes itens:

| Posição | ID | Demanda | Estimativa |
|---|---|---|---:|
| 1 | B01 | Correção na importação de NF-e | 5 |
| 2 | B04 | Identificação de NF-e duplicadas | 3 |
| 3 | B07 | Otimização da importação em lote | 5 |
| 4 | B05 | Melhoria nas mensagens de validação XML | 2 |
| 5 | B10 | Melhoria na exportação de relatórios fiscais | 3 |
| | **Total** | | **18 pontos** |

**Capacidade utilizada:** 90%.

**Capacidade restante:** 2 pontos.

O agente deixou B02 fora do planejamento por não haver evidência explícita de prazo regulatório ou risco imediato. B03 permaneceu bloqueada pela dependência de B02, enquanto B09 foi direcionada para refinamento por não possuir estimativa.

**Avaliação da execução:**

A V2 apresentou evolução importante em relação à primeira execução. Reconheceu que a prioridade regulatória de B02 não poderia ser presumida e passou a considerar B01 como uma demanda operacional de maior prioridade.

Entretanto, foi identificada inconsistência na aplicação dos critérios de desempate. A ordenação não respeitou integralmente a regra de menor estimativa entre demandas com os mesmos critérios de prioridade, urgência e impacto.

Também foram observadas classificações discutíveis em alguns itens, indicando a necessidade de critérios mais determinísticos.

**Principais oportunidades de melhoria:**
- Tornar os critérios de desempate mais objetivos e sequenciais.
- Estabelecer uma ordem de avaliação reproduzível.
- Evitar classificações definitivas quando faltarem evidências.
- Melhorar a consistência entre classificação, ordenação e seleção.

### 3.3. Terceira execução — V3

**Prompt utilizado:** `prompts/agente_planejamento_sprint_v3.md`

O agente selecionou os seguintes itens:

| Posição | ID | Demanda | Estimativa |
|---|---|---|---:|
| 1 | B01 | Correção na importação de NF-e | 5 |
| 2 | B05 | Melhoria nas mensagens de validação XML | 2 |
| 3 | B04 | Identificação de NF-e duplicadas | 3 |
| 4 | B07 | Otimização da importação em lote | 5 |
| 5 | B10 | Melhoria na exportação de relatórios fiscais | 3 |
| 6 | B08 | Atualização da documentação técnica fiscal | 2 |
| | **Total** | | **20 pontos** |

**Capacidade utilizada:** 100%.

**Capacidade restante:** 0 pontos.

O agente classificou B02, B03 e B09 com prioridade não determinada, indicando a necessidade de validação ou refinamento antes de uma decisão definitiva.

**Avaliação da execução:**

A V3 apresentou a evolução mais consistente entre as três versões.

O agente passou a distinguir fatos, inferências e informações não confirmadas, aplicou critérios determinísticos de desempate e evitou atribuir prioridade regulatória máxima a B02 sem evidências suficientes.

Também identificou corretamente a dependência entre B02 e B03 e a ausência de estimativa de B09.

Entretanto, foi identificada uma ressalva na regra de aproveitamento da capacidade. Após verificar que B06, de prioridade 5, não caberia nos 2 pontos restantes, o agente selecionou B08, de prioridade 6, utilizando a capacidade integral.

Essa decisão demonstra uma interpretação da regra de continuar avaliando os itens seguintes, mas evidencia que o comportamento de seleção de demandas de prioridade inferior quando uma demanda superior não cabe precisa ser interpretado à luz da estratégia de planejamento adotada.

**Principais pontos de atenção:**
- A regra de aproveitamento da capacidade restante ainda admite interpretações.
- Algumas classificações de urgência e impacto foram fundamentadas em inferências, sem métricas quantitativas no backlog.
- A classificação e a ordenação melhoraram, mas ainda dependem da qualidade das informações fornecidas.

## 4. Comparação entre as versões

| Critério | V1 | V2 | V3 |
|---|---|---|---|
| Aderência às instruções | Atendido | Atendido | Atendido |
| Análise do backlog | Atendido | Atendido | Atendido |
| Classificação das demandas | Parcial | Parcial | Melhorada |
| Tratamento de ambiguidades | Parcial | Melhorado | Melhorado |
| Priorização | Parcial | Melhorada | Mais consistente |
| Critérios de desempate | Pouco explícitos | Inconsistentes | Determinísticos |
| Respeito à capacidade | Atendido | Atendido | Atendido |
| Análise de dependências | Atendido | Atendido | Atendido |
| Tratamento de itens sem estimativa | Atendido | Atendido | Atendido |
| Transparência das justificativas | Parcial | Melhorada | Melhorada |

## 5. Evolução observada

A comparação das três execuções demonstra uma evolução gradual na orientação do agente.

**V1 — Estruturação inicial**

A primeira versão demonstrou capacidade de analisar o backlog e gerar um planejamento organizado, mas apresentou interpretação excessiva de informações regulatórias não confirmadas.

**V2 — Refinamento das decisões**

A segunda versão corrigiu a interpretação sobre a urgência de B02 e passou a priorizar problemas operacionais comprovados. Entretanto, apresentou inconsistências na aplicação dos critérios de desempate.

**V3 — Maior determinismo e transparência**

A terceira versão incorporou regras mais explícitas de classificação, priorização e desempate. Também passou a separar fatos, inferências e informações não confirmadas, melhorando a rastreabilidade das recomendações.

Apesar dos avanços, a seleção de demandas diante de restrições de capacidade ainda apresentou uma ambiguidade de interpretação.

## 6. Limitações do experimento

- O backlog utilizado é fictício e foi elaborado exclusivamente para avaliação experimental.
- As execuções foram realizadas com o Google Gemini, sem integração com sistemas reais.
- Não houve implementação de código ou automação do planejamento.
- As recomendações dependem da qualidade, da completude e da precisão das informações fornecidas.
- Não foram realizadas validações com equipes reais de desenvolvimento.
- As classificações de urgência e impacto podem envolver inferências quando o backlog não apresenta métricas ou evidências suficientes.
- Os resultados representam execuções experimentais e não comprovam, isoladamente, a capacidade de generalização do agente para outros cenários.

## 7. Resultado geral do experimento

O experimento demonstrou que o refinamento progressivo de prompts pode melhorar a organização, a consistência e a transparência das recomendações produzidas por um modelo de IA Generativa.

A evolução entre V1, V2 e V3 evidenciou que instruções mais específicas, critérios objetivos e regras explícitas para tratamento de ambiguidades contribuem para reduzir interpretações indevidas e tornar as decisões mais rastreáveis.

A V3 apresentou o resultado mais consistente dentro das três execuções avaliadas, embora ainda tenha demonstrado uma limitação na interpretação da regra de aproveitamento da capacidade restante.

## 8. Histórico de versões do agente

| Versão | Descrição | Status |
|---|---|---|
| V1 | Prompt inicial e primeira execução experimental | Concluída |
| V2 | Refinamento do tratamento de ambiguidades, classificações e critérios de priorização | Concluída |
| V3 | Refinamento das regras determinísticas, transparência e validação das decisões | Concluída |

**Experimento encerrado com três versões: V1, V2 e V3.**

## 9. Conclusão

O SprintPilot AI demonstrou, por meio de três execuções experimentais, como a Engenharia de Prompt pode orientar um modelo de IA Generativa na análise estruturada de demandas de um ambiente de desenvolvimento de sistemas fiscais.

O processo de refinamento permitiu identificar problemas de interpretação, melhorar os critérios de classificação e priorização e tornar as recomendações mais transparentes e consistentes.

Os resultados também reforçam que um agente de IA não deve apenas produzir uma resposta aparentemente coerente: precisa reconhecer informações ausentes, explicitar suas premissas, respeitar restrições e permitir que suas decisões sejam avaliadas.

A terceira versão apresentou a evolução mais consistente dentro do escopo proposto, mantendo limitações que devem ser consideradas na interpretação dos resultados.

O projeto foi concluído como um experimento de Engenharia de Prompt aplicada ao planejamento e à priorização de demandas fiscais, sem implementação de software ou integração com sistemas reais.