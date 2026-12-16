# 🚀 SprintPilot AI
### Agente Inteligente de Planejamento e Priorização de Sprints

## 📌 Sobre o projeto

O **SprintPilot AI** é um experimento de Engenharia de Prompt aplicado ao planejamento e à priorização de demandas de desenvolvimento de sistemas fiscais.

O projeto explora o uso de Inteligência Artificial Generativa para analisar itens de backlog, identificar dependências, classificar demandas, estabelecer prioridades e recomendar a composição de uma sprint, respeitando critérios de negócio e limites de capacidade.

O cenário utilizado representa uma equipe de desenvolvimento responsável pela manutenção e evolução de sistemas ERP e soluções de automação fiscal.

## 🎯 Objetivo

Desenvolver e avaliar um agente baseado em IA Generativa capaz de transformar um backlog de demandas em uma proposta estruturada de planejamento de sprint.

O experimento busca avaliar como o refinamento progressivo de instruções influencia a qualidade, a consistência e a transparência das recomendações produzidas pelo modelo.

## 🏢 Cenário de aplicação

O contexto simulado é o de uma equipe de Desenvolvimento de Sistemas Fiscais, responsável por atividades como:

- Importação e validação de documentos fiscais eletrônicos.
- Apuração e cálculo de tributos.
- Parametrização de regras tributárias.
- Integrações com serviços da SEFAZ.
- Adequações relacionadas à Reforma Tributária.
- Melhorias operacionais e manutenção de sistemas ERP.

As demandas representam situações comuns de um ambiente de desenvolvimento e sustentação de soluções fiscais.

## ⚙️ Parâmetros do experimento

| Parâmetro | Definição |
|---|---|
| Modelo de IA | Google Gemini |
| Duração da sprint | 2 semanas |
| Capacidade máxima | 20 pontos |
| Backlog de teste | 10 demandas fictícias |
| Quantidade de versões | 3 (V1, V2 e V3) |
| Abordagem | Engenharia de Prompt |
| Implementação em código | Não realizada nesta etapa |
| Integração com sistemas reais | Não realizada |

## 🧠 Funcionamento do agente

O agente recebe um backlog estruturado contendo informações como identificação, descrição, estimativa, solicitante, área impactada e dependências.

A partir dessas informações, deve:

1. Analisar as demandas apresentadas.
2. Classificar o tipo de cada demanda.
3. Avaliar urgência e impacto.
4. Identificar dependências e informações ausentes.
5. Estabelecer uma hierarquia de prioridades.
6. Ordenar as demandas conforme critérios definidos.
7. Recomendar a composição da sprint respeitando a capacidade disponível.
8. Justificar itens selecionados, não selecionados e encaminhados para refinamento.

O agente também deve distinguir fatos fornecidos no backlog de inferências e informações não confirmadas.

## 🔬 Metodologia experimental

O desenvolvimento foi conduzido por meio de ciclos de Engenharia de Prompt.

A metodologia consistiu em:

1. Definição do objetivo e do cenário de aplicação.
2. Construção de um backlog fictício para testes.
3. Elaboração do prompt inicial.
4. Execução do agente no Google Gemini.
5. Análise crítica das respostas.
6. Identificação de inconsistências e oportunidades de melhoria.
7. Refinamento das instruções.
8. Nova execução com o mesmo backlog.
9. Comparação dos resultados obtidos.

O mesmo backlog foi utilizado nas três execuções para permitir uma comparação experimental entre as versões.

## 📊 Evolução das versões

| Versão | Características | Resultado observado |
|---|---|---|
| V1 | Prompt inicial, critérios básicos de classificação e priorização. | Identificou a necessidade de melhorar o tratamento de ambiguidades e evitar suposições regulatórias. |
| V2 | Refinamento das classificações e do tratamento de informações não confirmadas. | Melhorou a priorização operacional, mas apresentou inconsistências nos critérios de desempate. |
| V3 | Regras determinísticas de priorização, desempate e distinção entre fatos e inferências. | Apresentou maior consistência e transparência, mantendo uma ressalva na interpretação do aproveitamento da capacidade. |

A V3 apresentou a evolução mais consistente entre as três versões avaliadas.

Os resultados completos e a análise comparativa estão disponíveis em `results/avaliacao_agente.md`.

## 📁 Estrutura do projeto

```text
SprintPilot AI/
│
├── docs/
│   ├── metodologia.md
│   └── objetivo_projeto.md
│
├── examples/
│   ├── backlog_teste.md
│   └── planejamento_gerado.md
│
├── prompts/
│   ├── agente_planejamento_sprint.md
│   └── agente_planejamento_sprint_v3.md
│
├── results/
│   └── avaliacao_agente.md
│
├── .gitignore
└── README.md
```

## 🧪 Como reproduzir o experimento

Para reproduzir as execuções:

1. Abra o arquivo `examples/backlog_teste.md`.
2. Escolha uma das versões disponíveis na pasta `prompts/`.
3. Copie o conteúdo integral do prompt escolhido.
4. Copie o conteúdo integral do backlog de teste.
5. Cole ambos em uma nova conversa no Google Gemini.
6. Analise a resposta gerada conforme os critérios documentados em `docs/metodologia.md`.

Para comparar as versões, utilize sempre o mesmo backlog.

## 📈 Principais aprendizados

O experimento permitiu observar que:

- A qualidade das respostas depende diretamente da clareza das instruções.
- Critérios de priorização precisam ser objetivos e hierarquizados.
- Informações ausentes não devem ser substituídas por suposições apresentadas como fatos.
- Dependências e restrições de capacidade precisam ser verificadas durante o planejamento.
- Critérios determinísticos de desempate contribuem para maior consistência.
- A avaliação crítica das respostas é fundamental para o refinamento de agentes baseados em IA Generativa.

## ⚠️ Limitações e escopo

Este projeto possui caráter experimental e educacional.

O agente foi avaliado por meio de prompts executados manualmente no Google Gemini, utilizando um backlog fictício.

Não foram desenvolvidos:
- Aplicação em Python.
- Interface de usuário.
- Integração com ferramentas de gestão de projetos.
- Conexão com sistemas ERP ou ambientes fiscais reais.
- Automação da execução do planejamento.

As recomendações produzidas não substituem a validação humana das prioridades e decisões de planejamento.

## 🔮 Possibilidades de evolução

Como possibilidades futuras, o conceito poderá ser explorado em:

- Integração com ferramentas de gestão de backlog.
- Automatização da análise e classificação de demandas.
- Desenvolvimento de uma interface para planejamento de sprints.
- Comparação de diferentes modelos de IA Generativa.
- Avaliação com backlogs reais e validação por equipes de desenvolvimento.

Essas possibilidades não fazem parte da implementação atual.

## 🛠️ Tecnologias e conceitos

- Inteligência Artificial Generativa.
- Google Gemini.
- Engenharia de Prompt.
- Gestão Ágil de Projetos.
- Backlog e Planejamento de Sprints.
- Priorização de demandas.
- Sistemas e Processos Fiscais.

## 📌 Status do projeto

**Concluído — três versões experimentais (V1, V2 e V3).**

O projeto cumpriu seu objetivo de avaliar e demonstrar o refinamento progressivo de um agente de IA Generativa aplicado ao planejamento e à priorização de demandas em um cenário de desenvolvimento de sistemas fiscais.

---

*SprintPilot AI — Engenharia de Prompt aplicada à gestão de demandas e ao planejamento de sistemas fiscais.*