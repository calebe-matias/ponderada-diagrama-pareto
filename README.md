# Ponderada do Diagrama de Pareto

a) A seguir está o diagrama que construí no Google Sheets conforme feito com os exemplos durante a instrução:


![Diagrama de Pareto](./Quantidade%20e%20Porcentagem%20Acumulada.png)

b) Considerando o princípio 80/20, as principais categorias de falhas são Erros de Lógica (50), Falhas de Integração (45), Erros de Interface (30) e Falhas de Performance (25). Essas quatro categorias somam 150 ocorrências, de um total de 195, representando 76,92% das falhas, ou seja, um valor muito próximo de 80%. Se for usado o critério de ultrapassar 80%, incluímos também Problemas de Compatibilidade (20), chegando a 87,18% do total.

![Diagrama de Pareto com Tabela](./Diagrama%20de%20Pareto.png)

c) Com base no Diagrama de Pareto, eu priorizaria para ação imediata os Erros de Lógica e Falhas de Integração, porque são as categorias mais frequentes e concentram quase metade das ocorrências. Em seguida, priorizaria Erros de Interface e Falhas de Performance porque completam o grupo de falhas que mais contribui para o total (quase 80% do total). Essa ordem de prioridade é a mais eficiente porque atuaria primeiro nas causas com maior impacto na redução geral de defeitos.

d) A implementação de práticas de engenharia de software de alta qualidade ajuda a mitigar essas falhas porque melhora a prevenção e a detecção antecipada de problemas. Testes automatizados (unitários, de integração e de interface) reduzem erros de lógica, integração e interface do sistema. Revisão de código e padronização de desenvolvimento diminuem falhas de implementação e aumentam a consistência entre módulos. Integração contínua e entrega contínua (CI/CD) ajudam a identificar incompatibilidades e quebras rapidamente. Testes de performance permitem detectar gargalos antes da entrega, e testes em diferentes ambientes/dispositivos reduzem problemas de compatibilidade. Além disso, boas práticas de banco de dados e segurança aumentam a confiabilidade do sistema e evitam falhas críticas futuras.