## Dores do usuário - Questionamentos que movem o projeto

° Quais são os principais setores industriais e de serviços presentes na região de São José dos Campos? 


° Como esses setores estão distribuídos geograficamente no município e na região, quais tipos de atividades produtivas predominam?


° Quais são os principais macroprocessos produtivos identificados nas empresas da região?


° Qual a relação entre os setores industriais presentes e o desenvolvimento tecnológico regional?


° Como o ecossistema produtivo regional se conecta com inovação, tecnologia e desenvolvimento econômico?


° Quais oportunidades de atuação profissional podem ser identificadas para o engenheiro de produção nesse contexto?


## Requisitos
Os requisitos são as necessidades e condições que o sistema deve atender para cumprir seus objetivos. Eles definem o que será desenvolvido e podem ser divididos em requisitos funcionais (o que o sistema faz) e não funcionais (como o sistema deve funcionar).


| Número do Requisito | Requisito Funcionais do Projeto |
|---------------------|-----------------------|
| RF1 | O dashboard deve apresentar uma visão geral dos setores econômicos de São José dos Campos e Região com base na RAIS |
| RF2 | O dashboard deve permitir a comparação entre setores econômicos |
| RF3 | O dashboard deve apresentar indicadores de emprego por setor |
| RF4 | O dashboard deve permitir a filtragem dos dados por ano |
| RF5 | O dashboard deve apresentar uma análise específica do setor aeronáutico |
| RF6 | O dashboard deve permitir a comparação do setor aeronáutico com outros setores |
| RF7 | O dashboard deve apresentar a distribuição geográfica dos dados (UF ou município) |
| RF8 | O dashboard deve apresentar gráficos interativos |
| RF9 | O dashboard deve permitir navegação entre diferentes telas |

| Número do Requisito | Requisito Não Funcionais do Projeto |
|---------------------|-----------------------|
| RNF1 | O dashboard deve apresentar boa performance na exibição dos dados |
| RNF2 | O dashboard deve ser intuitivo e de fácil utilização |
| RNF3 | Os dados apresentados devem ser confiáveis e consistentes |
| RNF4 | O dashboard deve suportar grande volume de dados da RAIS |
| RNF5 | O dashboard deve permitir atualização dos dados |
| RNF6 | O dashboard deve possuir visualização clara e organizada |
| RNF7 | O dashboard deve ser compatível com diferentes dispositivos |
| RNF8 | O dashboard deve apresentar tempo de resposta adequado |

## Backlog do Produto do Projeto
O backlog é uma lista organizada de todas as funcionalidades, melhorias e tarefas que precisam ser desenvolvidas em um projeto. Ele funciona como um planejamento dinâmico, onde as atividades são priorizadas de acordo com sua importância e necessidade.

| Rank | Prioridade | ID | User Story | Estimativa | Sprint | Requisito do Projeto |
|------|------------|----|------------|------------|--------|-----------------------|
| 1 | ALTA | US-1 | Como cliente, quero visualizar uma visão geral dos setores econômicos com base na RAIS para entender quais segmentos estão em destaque | 5 | 1 | RF01, RNF02, RNF06 |
| 2 | ALTA | US-4 | Como cliente, quero filtrar os dados pelo ano de 2024 para analisar  | 7 | 1 | RF04, RNF05 |
| 3 | MÉDIA | US-7 | Como cliente, quero visualizar dados por região (UF e município) para entender a distribuição geográfica na região | 5 | 1 | RF07, RNF04 |
| 4 | MÉDIA | US-8 | Como cliente, quero visualizar gráficos claros e interativos para facilitar a interpretação dos dados | 3 | 1 | RF08, RNF02 |
| 5 | ALTA | US-2 | Como cliente, quero comparar os setores econômicos para identificar quais possuem maior volume de vínculos empregatícios | 5 | 2 | RF02, RNF01 |
| 6 | ALTA | US-3 | Como cliente, quero visualizar indicadores de emprego por setor para apoiar análises estratégicas  | 5 | 2 | RF03, RNF03 |
| 7 | ALTA | US-5 | Como cliente, gostaria de visualizar em uma segunda tela focada no setor aeronáutico para aprofundar a análise | 5 | 2 | RF05, RNF06 |
| 6 | ALTA | US-6 | Como cliente, quero analisar o desempenho do setor aeronáutico em relação aos demais setores | 5 | 3 | RF06, RNF01|
| 9 | MÉDIA | US-9 | Como cliente, quero identificar tendências e padrões nos dados de emprego para apoiar decisões | 5 | 3 | RF03, RNF03|
| 10 | BAIXA | US-10 | Como cliente, quero navegar entre diferentes telas do dashboard para explorar os dados de forma intuitiva | 2 | 3 | RF09, RNF02 |
