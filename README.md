# Gestão de Projeto Ágil: Implementação de Framework Scrum

## 📋 Descrição do Projeto
Este repositório documenta a aplicação prática do framework Scrum no gerenciamento e governança de um portfólio de projetos de dados. O objetivo foi simular o papel de um Scrum Master/Agilista na organização de demandas, mapeamento de dores do cliente final, mitigação de impedimentos técnicos e garantia de entregas incrementais de valor em ciclos curtos (Sprints).

O projeto utiliza o ecossistema do **GitHub Projects** como ferramenta visual de acompanhamento de fluxo de trabalho.

## 🧠 Papéis e Responsabilidades Simulados
* **Product Owner:** Responsável pela priorização e refinamento do Product Backlog com foco estrito em KPIs de negócio.
* **Scrum Master (Meu Papel):** Facilitação das cerimônias ágeis, blindagem do time de desenvolvimento e atuação direta na resolução de impedimentos de infraestrutura (como depuração de conexões ODBC).
* **Developers:** Time técnico multifuncional focado na execução dos pipelines de dados, engenharia de software e modelagem de dashboards.

## ⏱️ Cerimônias e Dinâmicas Implementadas
* **Sprint Planning:** Definição da meta de entrega e quebra das Histórias de Usuário em tarefas técnicas granulares.
* **Daily Scrum:** Alinhamentos diários de 15 minutos baseados em três pilares analíticos: o que foi concluído, planejamento do dia atual e levantamento de pontos de bloqueio.
* **Sprint Review & Retrospective:** Demonstração prática do incremento de software funcional e análise de lições aprendidas (ex: gestão de riscos e tratamentos de erros de conversão de dados).

## 🗂️ Estrutura do Backlog & Histórias de Usuário (User Stories)
As demandas foram mapeadas seguindo o padrão oficial de desenvolvimento ágil, contendo descrições focadas no valor de negócio e critérios claros de aceitação:
* **`US01` - Dashboard Comercial de Margem de Lucro (Status: Concluído):** Entrega focada no módulo de faturamento e regras de negócio para análise de varejo.
* **`US02` - Banco de Dados Relacional para People Analytics (Status: Concluído):** Estruturação de dados relacionais garantindo integridade via chaves estrangeiras.
* **`US03` - Automação de Carga de Dados (ETL) com Python (Status: Em Progresso):** Sprint atual focada na otimização de pipelines logísticos utilizando a biblioteca Pandas.

