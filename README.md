# ATIV-01-machine-learning
Atividade 01 - Conceitos básicos de Machine Learning

## Questão 1 - O que é Machine Learning?

Machine Learning (ML) é uma subárea da Inteligência Artificial em que sistemas aprendem padrões a partir de dados sem serem explicitamente programados para cada tarefa. 
A maior parte dos sistemas modernos de visão computacional e processamento de linguagem natural são, em essência, sistemas de ML que aprendem a partir de dados para realizar tarefas cada vez mais surpreendentes.  
O crescimento da área é expressivo: o número de trabalhos publicados na plataforma de acesso aberto ArXiv quase dobrou desde o final de 2023, com mais de 30 mil artigos relacionados à IA disponíveis no repositório ao final de 2024.  
Exemplo: Um sistema de e-mail que aprende a identificar spam. Com o tempo, o modelo analisa milhares de e-mails e identifica padrões sozinho — como palavras suspeitas e remetentes desconhecidos — sem que um programador precise definir cada regra manualmente.

site pesquisado -> [https://machinelearningmastery.com/5-most-influential-machine-learning-papers-2024/]

## Questão 2 - Conjunto de Treinamento, Validação e Teste
A divisão dos dados em subconjuntos é uma etapa fundamental no desenvolvimento de modelos de ML. 
O conjunto de treinamento é utilizado para construir o modelo com diferentes configurações de parâmetros, e cada modelo treinado é então avaliado com o conjunto de validação. 
Já o conjunto de teste é reservado exclusivamente para a avaliação final. A divisão aleatória de dados em conjuntos de treinamento e teste pode levar a resultados não confiáveis, especialmente em amostras pequenas — o que reforça a importância de métodos robustos de validação. 
Em relação às proporções: quando se dispõe de poucos dados, é comum usar 70% para treinamento/validação e 30% para teste; já em conjuntos muito grandes, como páginas da web usadas em deep learning, é usual destinar 98% ao treinamento, 1% à validação e 1% ao teste.
Exemplo: Imagine treinar um modelo para detectar tumores em exames de imagem. O conjunto de treinamento ensina o modelo com milhares de imagens rotuladas. O de validação ajuda a calibrar os hiperparâmetros. O de teste avalia o desempenho real com imagens que o modelo nunca viu.

sites pesquisados -> (https://pmc.ncbi.nlm.nih.gov/articles/PMC8360533/)
(https://digestize.medium.com/training-validation-and-testing-sets-in-machine-learning-ac3a2b997a64)

## Questão 3 - Dados Ausentes

Dados ausentes são um desafio recorrente em conjuntos de dados reais. O tratamento adequado de valores ausentes é fundamental para garantir estimativas e decisões confiáveis, especialmente em áreas de alto impacto, como a pesquisa clínica.
As abordagens variam conforme o contexto: métodos tradicionais de ML para imputação incluem K-Nearest Neighbors (KNN), MissForest e Multiple Imputation by Chained Equations (MICE). Devido à limitação dessas abordagens em capturar padrões complexos nos dados, estudos recentes desenvolveram estratégias baseadas em deep learning, como redes adversariais generativas (GANs) e auto-encoders variacionais.
Uma revisão sistemática publicada em 2023 reforça essa tendência: mais de 100 artigos publicados entre 2014 e 2023 foram analisados criticamente quanto aos métodos de imputação por ML, confirmando o crescimento e a relevância dessas técnicas em diferentes domínios.
Exemplo: Em dados meteorológicos com leituras ausentes por falha de equipamento, pesquisadores testaram 20 métodos de ML para imputação de valores ausentes em dados de observação meteorológica, demonstrando que os métodos de aprendizado de máquina são eficazes para diferentes categorias climáticas.

sites pesquisados -> https://www.sciencedirect.com/science/article/abs/pii/S093336572300101X
https://arxiv.org/pdf/2505.17524
https://www.mdpi.com/1999-4893/16/9/422

## Questão 4 - Matriz de Confusão
A matriz de confusão é uma das ferramentas mais utilizadas para avaliar modelos de classificação em ML. É uma representação tabular que contém quatro combinações entre valores previstos e reais: Verdadeiro Positivo (VP), Verdadeiro Negativo (VN), Falso Positivo (FP) e Falso Negativo (FN). Essa matriz é essencial para calcular métricas como Recall, F1-score, Acurácia e Precisão. 
Do ponto de vista científico, a matriz de confusão é uma tabulação cruzada empregada para descrever os parâmetros básicos a partir dos quais o desempenho preditivo do modelo de classificação pode ser obtido. O desempenho de qualquer modelo de classificação pode ser inferido com base em quanto ele categoriza corretamente os casos ou comete equívocos. 
As métricas derivadas dela são definidas matematicamente da seguinte forma (Yuan & Xi-qu, 2023 apud ASCNet, 2025):

Acurácia = (VP + VN) / (VP + VN + FP + FN)
Precisão = VP / (VP + FP)
Recall = VP / (VP + FN)
F1-Score = 2 × (Precisão × Recall) / (Precisão + Recall) 

Exemplo: Em diagnóstico de doenças, um modelo que classifica pacientes como doentes ou saudáveis pode ter alta acurácia geral, mas a matriz de confusão revela se ele está errando mais nos falsos negativos — o que em medicina pode ser crítico, pois significa deixar doentes sem diagnóstico.

site pesquisado -> https://www.sciencedirect.com/topics/engineering/confusion-matrix

## Questão 5 - Áreas de Aplicação
Saúde: Uma busca no PubMed utilizando os termos "machine learning" ou "inteligência artificial" restrita ao ano de 2023 resultou em um conjunto inicial de 23.306 publicações, o que demonstra a enorme relevância do ML na área médica. A combinação da inteligência artificial com a patologia digital emergiu como uma força transformadora na saúde e na pesquisa biomédica. 
Agricultura: Com uma população global crescente, mudanças climáticas e recursos naturais limitados, a agricultura de precisão — impulsionada por ML, deep learning e aprendizado ensemble — emergiu como uma solução poderosa para promover práticas agrícolas sustentáveis. Estudos recentes confirmam isso na prática: pesquisadores utilizaram modelos CNN para monitorar a qualidade de bananas com base em imagens térmicas, atingindo 99% de precisão preditiva. 
Essas duas áreas têm impacto direto na qualidade de vida da população e no desenvolvimento econômico — especialmente no Brasil, onde saúde pública e agronegócio são pilares estratégicos.

sites pesquisados -> https://www.medrxiv.org/content/10.1101/2024.02.28.24303482v3.full.pdf
https://premierscience.com/pjpb-24-460/
https://www.sciencedirect.com/science/article/pii/S2949736125000338
