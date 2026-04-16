# Revisão da Literatura com Scispace

### Nome: Calil Lima, Tiago dos Santos
----

Após a sexecução do prompt apresente:

### Questões de pesquisa geradas:
- What are the latest machine learning techniques for type 2 diabetes detection including classification, regression, and clustering (2020-2026)?
- What are the problem descriptions and application areas for machine learning in type 2 diabetes detection?
- What are the current challenges in the literature regarding machine learning for type 2 diabetes diagnosis?
- What are the latest machine learning techniques for type 2 diabetes detection including classification, regression, and clustering (2020-2026)?
- What are the problem descriptions and application areas for machine learning in type 2 diabetes detection?
- What are the current challenges in the literature regarding machine learning for type 2 diabetes diagnosis?

### Strings de busca utilizadas pela ferramenta
- "Diabetes Mellitus, Type 2"[MeSH Terms] AND "Machine Learning"[MeSH Terms] AND (detection[Title/Abstract] OR classification[Title/Abstract])
- "Diabetes Mellitus, Type 2"[Title/Abstract] AND "Machine Learning"[Title/Abstract] AND (regression[Title/Abstract] OR clustering[Title/Abstract])
- all:"type 2 diabetes"+AND+all:"machine learning"+AND+(classification+OR+regression+OR+clustering)
- all:"type 2 diabetes"+AND+all:"machine learning"+AND+challenges

### Lista dos 8 artigos escolhidos:
- Automatically Explaining Machine Learning Prediction Results: A Demonstration on Type 2 Diabetes Risk Prediction
- Supervised Machine Learning based Ensemble Model for Accurate Prediction of Type 2 Diabetes
- HealthEdge: A Machine Learning-Based Smart Healthcare Framework for Prediction of Type 2 Diabetes in an Integrated IoT, Edge, and Cloud Computing System
- Supervised Machine Learning based Ensemble Model for Accurate Prediction of Type 2 Diabetes
- Automatically explaining machine learning prediction results: a demonstration on type 2 diabetes risk prediction
- Unsupervised Latent Pattern Analysis for Estimating Type 2 Diabetes Risk in Undiagnosed Populations
- Predicting Gene Disease Associations in type 2 Diabetes Using Machine Learning on Single-Cell RNA-Seq Data
- Enhancing Metabolic Syndrome Prediction with Hybrid Data Balancing and Counterfactuals


### Texto de revisão da literatura gerado pela ferramenta:
## TL;DR

Sistemas de aprendizado de máquina para detecção de diabetes tipo 2 focam em identificar casos presentes ou predizer risco futuro usando dados clínicos e registros eletrônicos, com maior uso de modelos de classificação e desempenho promissor (AUC≈0,88), porém com desafios em validade externa e interpretabilidade.

----

## Detecção do diabetes tipo 2

A detecção aborda tanto o diagnóstico/triagem de casos já existentes quanto a previsão de incidência futura, usando variáveis clínicas, demográficas e de estilo de vida. Revisões e metanálises mostram que a literatura concentra-se em modelos de classificação aplicados a coortes e bases administrativas para distinguir entre quem tem/terá diabetes e quem não terá [1] [2].  
- Propósito principal  
  - **Triagem e diagnóstico**: identificação de casos atuais e auxiliares à decisão clínica [1].  
  - **Predição de incidência**: estimativa do risco de desenvolver T2DM em horizonte temporal definido [2].  
- Desempenho resumido  
  - **Acurácia combinada** reportada na meta-análise foi de aproximadamente 0,86 [1].  
  - **AUC sumarizada** para predição de incidência foi estimada em 0,88 [2].

----

## Áreas de aplicação

Esta literatura é aplicada em contextos clínicos diretos, vigilância em saúde pública e ferramentas de triagem populacional, incluindo aplicações móveis e EHR-driven. Revisões mapeiam o uso majoritário de registros eletrônicos de saúde (EHR) como fonte de dados e destacam estudos voltados para rastreamento populacional e programas de prevenção [3].  
- Cenários comuns  
  - **Clínica**: suporte à decisão para médicos e identificação de pacientes de alto risco [3].  
  - **Saúde pública**: estratificação de risco em populações para programas preventivos [3].  
  - **Triagem móvel e comunitária**: modelos simplificados para rastreamento fora de centros especializados, frequentemente comparando múltiplos algoritmos para escolher o mais prático [4].  
- Validação e tradução  
  - **Validação interna é frequente**, porém **validação externa é rara**, o que limita generalização clínica [3].  
  - Modelos multimodais tendem a superar modelos unimodais, mas são menos comuns [3].

----

## Tarefas de ML e algoritmos

A maioria dos estudos usa tarefas de classificação; há uso menor de regressão para estimativa contínua de risco e agrupamento para descoberta de subgrupos. A tabela abaixo compara as tarefas, exemplos de algoritmos e observações práticas extraídas das revisões.

| Tarefa | Exemplos de algoritmos | Observações |
|---|---:|---|
| Classificação | Decision Trees, Random Forest, SVM, Logistic Regression, Neural Networks | Predominante na literatura; Decision Trees e métodos baseados em árvores costumam apresentar desempenho superior em revisões sistemáticas [1] [5]. |
| Regressão | Regressão logística (probabilística), regressão linear para marcadores contínuos | Usada para estimar risco numérico ou valores de biomarcadores; menos frequente que classificação [3]. |
| Agrupamento | K-means, hierarchical clustering | Aplicado para identificar perfis de risco ou trajetórias, usado em estudos exploratórios e análises de subgrupos [3] [6]. |

- Tendências em algoritmos  
  - **Modelos baseados em árvores** (Decision Trees, Random Forest) aparecem como entre os melhores em metas-analíticas e revisões [1] [5].  
  - **Redes neurais e deep learning** são usadas, especialmente em dados complexos, mas algumas revisões relatam desempenho subótimo relativo a métodos mais simples quando dados são pequenos ou muito “limpos” [5] [6].  
- Métricas usadas  
  - **AUC, sensibilidade e especificidade** são medidas recorrentes para avaliar discriminação [2] [3].

----

## Principais desafios identificados

Os estudos coincidem em obstáculos técnicos e de validade que limitam a implementação clínica e a generalização dos modelos. A seguir estão os desafios mais citados e suas implicações documentadas.  
- **Desbalanceamento de classes** — classes desbalanceadas afetam desempenho e exigem técnicas de balanceamento; revisões apontam que correções melhoram eficiência do modelo [5].  
- **Interpretabilidade** — falta de transparência sobre features e modelos reduz aceitabilidade clínica e explicação dos preditores [5] [3].  
- **Qualidade e heterogeneidade dos dados** — variabilidade em conjuntos de dados, faltantes e pré-processamento influencia fortemente resultados e dificulta comparação entre estudos [5] [7].  
- **Validação externa limitada** — a maioria dos estudos faz validação interna; poucos realizam validação externa ou calibração adequada, comprometendo generalização para outras populações [3].  
- **Privacidade e integração de dados** — uso de EHR e dados sensíveis traz desafios de privacidade e interoperabilidade para modelos multicêntricos [7].  
- **Heterogeneidade metodológica** — diferenças em features reportadas, janelas temporais e métricas impedem consenso sobre o “melhor” algoritmo, apesar de árvores frequentemente se destacarem [5] [1].  

----

References
[1]
“A Deep Learning Approach for Type-2 Diabetes Risk Prediction – A Review,” June 2025, doi: 10.5281/zenodo.15766763.
[2]
M. O. Olusanya, R. E. Ogunsakin, M. Ghai, and M. Adeleke, “Accuracy of Machine Learning Classification Models for the Prediction of Type 2 Diabetes Mellitus: A Systematic Survey and Meta-Analysis Approach,” International Journal of Environmental Research and Public Health, vol. 19, no. 21, pp. 14280–14280, Nov. 2022, doi: 10.3390/ijerph192114280.
[3]
A. Singh, “A review on prediction of diabetes type 2 by machine learning techniques,” vol. 12, no. 3, pp. 5638–5651, Apr. 2021, doi: 10.17762/TURCOMAT.V12I3.2238.
[4]
J. Chen, “Application and Challenges of Machine Learning in Prediction of Type 2 Diabetes: A Systematic Review,” Theoretical and natural science, vol. 132, no. 1, pp. 104–113, Oct. 2025, doi: 10.54254/2753-8818/2025.dl27358.
[5]
F.-A. Luis, N. Julieta, M. Luis, and G.-G. J. A., “Machine Learning and Deep Learning Predictive Models for Type 2 Diabetes: a Systematic Review”, doi: 10.1186/s13098-021-00767-9.
[6]
D. Anggriani et al., “Transforming the Diabetes Mellitus Diagnosis and Treatment Using Data Technology: Comprehensive Analysis of Deep Learning and Machine Learning Methodologies,” vol. 1, no. 1, pp. 26–32, June 2024, doi: 10.69930/jsi.v1i1.71.
[7]
F. Mohsen, H. R. H. Al-Absi, N. A. Yousri, N. E. Hajj, and Z. Shah, “A scoping review of artificial intelligence-based methods for diabetes risk prediction,” June 2024, doi: 10.60692/8arp3-wan28.

----

### Tabela Comparativa dos Artigos analisados

| Referência / Artigo | Técnica(s) Utilizada(s) | Atributos Principais | Tipo de Tarefa | Pré-processamento | Métricas de Avaliação | Principais Contribuições |
|---------------------|------------------------|----------------------|----------------|-------------------|----------------------|---------------------------|
| HealthEdge | Random Forest (RF), Regressão Logística (LR) | Gravidez, Glicose, IMC, Idade, Pressão Arterial, Insulina | Classificação | Remoção de nulos, Normalização, RFECV, SMOTE | Acurácia, Recall, Precisão, F1, AUC | Propõe um framework integrado de IoT, Edge e Cloud Computing |
| Levine et al. (Phenotyping) | Hierarchical Clustering (HC) | Glicose pós-refeição, Carboidratos, Fibras, Proteínas, Gorduras | Agrupamento | Min-max scaling | Adjusted Rand Index (ARI), Validez de face (Likert), Critério CH | Metodologia para fenotipagem comportamental-clínica personalizada |
| Onah & Toledo (Genomics) | Extra Trees Classifier (ETC), PLS-DA | Expressão gênica scRNA-seq (células beta) | Classificação | Filtragem de células, Normalização, Log-transformação, Reamostragem | Acurácia, Precisão, Recall, F1, AUC-ROC | Identificação de assinaturas gênicas de diabetes em resolução de célula única |
| MetaBoost | XGBoost, RF, TabNet, MLP, DT, LR | Idade, Sexo, Raça, IMC, Glicose, Triglicerídeos, HDL, Ácido Úrico | Classificação | Imputação média, Encoding, MetaBoost (Hybrid: SMOTE, ADASYN, CTGAN) | Acurácia, Precisão, Recall, F1 | Framework híbrido de balanceamento de dados e análise contrafactual para MetS |
| Akula et al. (Ensemble) | Ensemble (SVM, RF, Gradient Boosting), KNN, DT, Naive Bayes, MLP | Idade, Sexo, Altura, Peso, IMC, Pressão Arterial | Classificação | Limpeza (NaN), Normalização (Scaling) | Acurácia, Precisão, Sensibilidade, Especificidade, F1 | Modelo Ensemble de média ponderada que melhora resultados no Practice Fusion e PIMA |
| Kumar et al. (Unsupervised) | NMF (Non-negative Matrix Factorization), XGBoost | Comorbidades (ICD-10) e Medicamentos (RxNorm) | Agrupamento / Predição | Matriz CSR, Filtragem de pacientes (mínimo de 5 covariáveis) | Jaccard Similarity, MCC, AUC-ROC, BS, F1 | Estrutura não supervisionada para estimar risco em populações não diagnosticadas via multimorbidade |
| Jain et al. (Gender study) | RF, SVC, BART, RVM | Idade, IMC, Estilo de Vida, Razão Cintura-Altura (WHtR) | Classificação | Categorização de idade, Tratamento de multicolinearidade | Acurácia, Precisão, Recall, F1 | Análise comparativa de modelos frequentistas vs Bayesianos com foco em gênero |
| Luo (Interpretability) | Associative Classifier (baseado em regras) | Histórico de 3 anos (diagnósticos, labs, medicamentos, vital) | Classificação | Discretização de atributos contínuos | Sensibilidade, Especificidade, Acurácia, AUC, PPV, NPV | Método para explicar resultados de qualquer modelo de ML sem perda de acurácia |








  






