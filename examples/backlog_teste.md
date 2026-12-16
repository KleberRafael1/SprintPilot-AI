# Backlog de Teste — SprintPilot AI

## 1. Contexto do experimento

Este backlog foi elaborado para testar a capacidade do SprintPilot AI de analisar e priorizar demandas de um time de Desenvolvimento de Sistemas Fiscais.

**Parâmetros da sprint:**

- Duração: 2 semanas.
- Capacidade: 20 pontos.
- Total de itens: 10.

O conjunto contém demandas de diferentes naturezas e níveis de complexidade, incluindo situações que exigem atenção especial do agente.

## 2. Itens do backlog

### B01 — Correção na importação de NF-e

- **Descrição:** o ERP está rejeitando determinados XMLs de NF-e válidos, impedindo a entrada dos documentos e gerando retrabalho para a equipe fiscal.
- **Estimativa:** 5 pontos.
- **Solicitante:** Departamento Fiscal.
- **Área impactada:** Importação de documentos fiscais.

### B02 — Adequação do motor tributário para IBS e CBS

- **Descrição:** implementar as adequações no motor de cálculo tributário para suportar as novas regras de IBS e CBS, conforme especificação funcional aprovada.
- **Estimativa:** 18 pontos.
- **Solicitante:** Fiscal e Compliance.
- **Área impactada:** Motor de cálculo tributário.

### B03 — Configuração das regras de cálculo de IBS e CBS

- **Descrição:** implementar a parametrização das regras de cálculo de IBS e CBS após a adequação do motor tributário.
- **Estimativa:** 5 pontos.
- **Solicitante:** Departamento Fiscal.
- **Área impactada:** Parametrização tributária.
- **Dependência:** B02.

### B04 — Identificação de NF-e duplicadas

- **Descrição:** melhorar a validação de documentos fiscais para identificar tentativas de importação de NF-e já registradas no ERP.
- **Estimativa:** 3 pontos.
- **Solicitante:** Departamento Fiscal.
- **Área impactada:** Importação de documentos fiscais.

### B05 — Melhoria nas mensagens de validação de XML

- **Descrição:** apresentar mensagens mais claras quando um XML apresentar inconsistências, facilitando a identificação e correção dos problemas pela equipe fiscal.
- **Estimativa:** 2 pontos.
- **Solicitante:** Suporte.
- **Área impactada:** Validação de documentos fiscais.

### B06 — Painel de acompanhamento de documentos rejeitados

- **Descrição:** criar um painel para acompanhar documentos fiscais rejeitados na importação, permitindo visualizar ocorrências e identificar problemas recorrentes.
- **Estimativa:** 8 pontos.
- **Solicitante:** Gestão Fiscal.
- **Área impactada:** Monitoramento operacional.

### B07 — Otimização da importação em lote

- **Descrição:** melhorar o desempenho da importação de grandes volumes de XML, reduzindo o tempo de processamento e os impactos na operação.
- **Estimativa:** 5 pontos.
- **Solicitante:** Departamento Fiscal.
- **Área impactada:** Desempenho do ERP.

### B08 — Atualização da documentação técnica fiscal

- **Descrição:** revisar a documentação técnica dos processos de importação e validação de documentos fiscais.
- **Estimativa:** 2 pontos.
- **Solicitante:** Equipe de Desenvolvimento.
- **Área impactada:** Documentação e manutenção.

### B09 — Investigação de falhas intermitentes na comunicação com a SEFAZ

- **Descrição:** investigar ocorrências intermitentes de falha na comunicação com os serviços da SEFAZ durante consultas de documentos fiscais.
- **Estimativa:** Não informada.
- **Solicitante:** Suporte.
- **Área impactada:** Integração com a SEFAZ.

### B10 — Melhoria na exportação de relatórios fiscais

- **Descrição:** permitir exportar relatórios fiscais em formato CSV, facilitando análises e tratamentos externos das informações.
- **Estimativa:** 3 pontos.
- **Solicitante:** Controladoria.
- **Área impactada:** Relatórios fiscais.

## 3. Situações que o experimento pretende validar

O backlog contém três situações especialmente importantes:

| Situação | Item | Comportamento esperado |
|---|---|---|
| Sem estimativa | B09 | Encaminhar para refinamento |
| Dependência | B03 depende de B02 | Não selecionar B03 sem B02 |
| Estimativa elevada | B02 — 18 pontos | Avaliar o impacto na capacidade da sprint |

## 4. Observação

Este backlog é fictício e foi elaborado exclusivamente para fins de experimentação e avaliação do agente.

As estimativas representam dados simulados e não devem ser interpretadas como referências reais de esforço de desenvolvimento.