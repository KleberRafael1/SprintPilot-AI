# Objetivo do Projeto — SprintPilot AI

## 1. Contexto

O planejamento de uma sprint é uma atividade importante para equipes que trabalham com desenvolvimento e manutenção de sistemas.

A organização do backlog exige análise das demandas, avaliação de prioridades, identificação de dependências e consideração da capacidade disponível do time.

Nesse contexto, a Inteligência Artificial Generativa pode atuar como apoio ao processo de planejamento, auxiliando na classificação e organização dos itens de backlog.

## 2. Problema

A priorização de demandas pode se tornar subjetiva quando não existem critérios claros e regras bem definidas.

Além disso, backlogs podem apresentar itens sem estimativas, descrições incompletas, dependências entre atividades e demandas cujo esforço compromete grande parte da capacidade da sprint.

Sem uma análise estruturada, existe o risco de elaborar planejamentos incompatíveis com a capacidade do time ou que não considerem adequadamente as prioridades do negócio.

## 3. Objetivo geral

Desenvolver e avaliar um agente baseado em Inteligência Artificial Generativa capaz de analisar itens de backlog, classificar demandas, identificar dependências e recomendar a composição de uma sprint, respeitando critérios de priorização e a capacidade disponível do time.

## 4. Objetivos específicos

- Definir o papel e as responsabilidades do agente.
- Estabelecer critérios objetivos de classificação e priorização.
- Identificar dependências entre itens do backlog.
- Tratar itens sem estimativas ou com informações insuficientes.
- Recomendar a seleção de atividades respeitando a capacidade da sprint.
- Gerar justificativas para as decisões de priorização.
- Avaliar a consistência e a qualidade das recomendações produzidas.
- Refinar as instruções do agente a partir dos resultados obtidos.

## 5. Cenário de aplicação

O projeto utiliza como cenário de referência um time de Desenvolvimento de Sistemas Fiscais, responsável pela manutenção e evolução de sistemas ERP e soluções de automação tributária.

O agente será submetido a um backlog simulado contendo demandas relacionadas a:

- Importação e validação de documentos fiscais.
- Adequações tributárias.
- Correções de funcionalidades.
- Melhorias operacionais.
- Desempenho de sistemas.
- Integrações com serviços da SEFAZ.
- Documentação técnica.

O planejamento experimental considera uma sprint de duas semanas, com capacidade de 20 pontos.

## 6. Funcionamento esperado

O agente deverá:

1. Receber uma lista de itens de backlog.
2. Analisar as informações disponíveis em cada item.
3. Classificar as demandas por tipo, urgência e impacto.
4. Identificar dependências e informações ausentes.
5. Aplicar os critérios de priorização definidos.
6. Selecionar os itens compatíveis com a capacidade da sprint.
7. Apresentar a justificativa de cada decisão.
8. Separar os itens que ficaram fora da sprint e aqueles que precisam de refinamento.

## 7. Limitações e premissas

- O agente utilizará exclusivamente as informações fornecidas no backlog.
- Não deverá inventar estimativas, dependências ou regras de negócio.
- A seleção deverá respeitar a capacidade disponível.
- Recomendações não substituem a avaliação do Product Owner e da equipe.
- O experimento será realizado inicialmente com Inteligência Artificial Generativa, sem integração com ferramentas reais de gestão de projetos.
- Os resultados serão avaliados qualitativamente, considerando a aderência às regras estabelecidas.

## 8. Resultados esperados

Obter um agente capaz de apoiar o planejamento de sprints de maneira estruturada, transparente e fundamentada em critérios definidos.

Espera-se demonstrar como a Engenharia de Prompt pode contribuir para transformar uma lista de demandas em uma recomendação organizada de planejamento, identificando limitações e evitando decisões baseadas em informações não fornecidas.

## 9. Evolução futura

Como possibilidades de evolução, o projeto poderá explorar:

- Integração com ferramentas de gestão de backlog.
- Leitura automatizada de planilhas.
- Implementação de uma interface utilizando Python.
- Histórico de planejamentos e comparações entre sprints.
- Indicadores de capacidade, priorização e execução.
- Evolução para um agente integrado a outros processos de desenvolvimento.