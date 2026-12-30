# ai-inference-pipeline
# The Good, The Bad, and The Perception of Stress

- Pipeline de inferência de IA, de ponta a ponta, para predição de stress a partir de conectividade cerebral em rsfMRI.

## Da meta anual ao TCC

- Minha meta do ano era **implementar um pipeline de inferência de IA funcionando ponta a ponta**.
- No final, essa meta se tornou o meu Trabalho de Conclusão de Curso em Engenharia da Computação.
- Faço parte do projeto de pesquisa *The Good, The Bad, and The Perception of Stress*, da disciplina de Atividade Científica, que é a base do meu TCC.
- O projeto traz o problema científico.
- Meu foco é transformar os modelos em um pipeline que recebe dados e entrega uma predição.

## Minha contribuição

- Realizei testes com os seguintes modelos:
  - Logistic Regression
  - Elastic Net
  - Random Forest
  - SVM
- Implementei a parte de inferência do pipeline.
- Trabalhei com vários tipos de grafos para representar a conectividade cerebral.

## O pipeline

- **Entrada:** recebe os dados de rsfMRI de um participante.
- **Representação:** matrizes ROI–ROI, métricas de grafos e conectividade dinâmica.
- **Transformação:** aplica a remoção de redundância, a seleção de features e o PCA ajustados no treino.
- **Inferência:** carrega o modelo salvo e prediz baixo ou alto stress.
- **Saída:** entrega a predição e a explicação (SHAP).

## Modelos de classificação

- Logistic Regression
- Elastic Net
- Random Forest
- SVM
- k-NN
- XGBoost
- LightGBM
- Gradient Boosting
- Naive Bayes
- Ensembles

## Validação

- Nested Cross Validation
- Grid Search
- Calibração
- Bootstrap

## Interpretabilidade

- SHAP
- Feature Importance

## Métricas

- F1-Score
- ROC-AUC
- PR-AUC
- Matriz de confusão

## Critérios de conclusão

- [ ] Pré-processamento e extração de features reproduzíveis
- [ ] Treino e avaliação da classificação
- [ ] Modelo e transformações salvos juntos
- [ ] Um único comando vai do dado de entrada até a predição
- [ ] Teste do pipeline com dados não usados no treino

## Resultados esperados

- Modelos robustos para predição de stress
- Comparação entre modelos e representações de conectividade
- Identificação de padrões relevantes de conectividade cerebral
- Visualizações e análises interpretáveis
- Publicação científica em periódico internacional

## Aviso

- Projeto de pesquisa.
- Não é uma ferramenta de diagnóstico.