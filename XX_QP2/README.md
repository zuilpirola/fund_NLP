# QP2 — Projeto individual: modelos pré-treinados da família BERT

## Objetivo

Neste projeto individual, cada aluno irá aplicar um modelo pré-treinado da família BERT a uma tarefa de processamento de linguagem natural (NLP), avaliar os resultados e comunicar o trabalho num relatório técnico e numa apresentação.

**O trabalho é individual em todas as suas componentes:** cada aluno define e implementa o projeto, prepara e submete o seu próprio relatório e realiza a sua própria apresentação.

O projeto pretende avaliar a compreensão dos modelos pré-treinados estudados no curso, incluindo a escolha do modelo, a preparação dos dados, a implementação da tarefa e a interpretação crítica dos resultados.

## Escolha da tarefa, dos dados e do modelo

Cada aluno pode escolher **qualquer tarefa de NLP** e **qualquer modelo da família BERT** disponível, por exemplo, no Hugging Face. A escolha deve ser adequada ao problema e devidamente justificada no relatório.

O aluno pode utilizar:

- um dataset existente, obtido de um repositório, artigo ou outra fonte documentada; ou
- o dataset que está a utilizar na sua tese, desde que possa ser utilizado neste trabalho e que a sua origem e características sejam descritas.

O enunciado não restringe a tarefa a uma aplicação específica. Exemplos incluem classificação de texto ou sentimento, reconhecimento de entidades, question answering, deteção de toxicidade, similaridade semântica e outras tarefas de NLP.

O modelo deve pertencer à família BERT ou ser uma variante baseada em BERT (por exemplo, BERT, DistilBERT ou RoBERTa). O aluno deve indicar se está a utilizar um modelo já ajustado para a tarefa ou se fez fine-tuning de um modelo pré-treinado, e explicar essa escolha.

## Requisito obrigatório: baseline

O projeto deve incluir pelo menos uma **baseline** para contextualizar os resultados do modelo BERT. A baseline deve ser apropriada à tarefa e descrita no relatório. Por exemplo, para classificação de texto, pode ser utilizada uma representação TF-IDF com um classificador tradicional, como regressão logística ou Naive Bayes.

O aluno deve comparar os resultados da baseline com os do modelo BERT usando os mesmos dados de teste e métricas comparáveis. Se a tarefa exigir outro tipo de baseline, deve explicar a escolha.

## Relatório técnico

O relatório deve incluir, no mínimo, as secções seguintes:

1. **Abstract** — resumo do problema, dos dados, do método e dos principais resultados.
2. **Introduction** — contextualização e motivação da tarefa, com pelo menos **cinco artigos científicos** relevantes, incluindo trabalhos relacionados e, sempre que possível, investigação recente.
3. **Dataset** — descrição e contextualização dos dados; origem e referências; dimensão e estrutura; rótulos ou campos relevantes; divisões em treino, validação e teste; e pré-processamento aplicado. Se for utilizado um dataset da tese, explicar a sua proveniência e a seleção dos dados usados neste projeto.
4. **Task and method** — descrição da tarefa e do objetivo da implementação, apoiada por pelo menos **três referências** relevantes; descrição do modelo pré-treinado escolhido, incluindo a sua origem e características pertinentes; tokenizer; e método de aplicação ou fine-tuning.
5. **Experimental setup** — descrição da baseline, das divisões dos dados, das configurações e dos hiperparâmetros principais, bem como dos recursos computacionais relevantes para reproduzir o trabalho.
6. **Results** — resultados da baseline e do modelo BERT, avaliados com métricas adequadas à tarefa. Apresentar tabelas ou figuras quando forem úteis e explicar o que os valores medem.
7. **Discussion** — interpretação e comparação dos resultados, análise de exemplos de erro, limitações e, quando relevante, possíveis vieses dos dados ou do modelo.
8. **Conclusion** — síntese das conclusões e possíveis próximos passos.
9. **References** — lista completa das referências citadas, incluindo artigos, dataset e modelo utilizado.

As decisões de pré-processamento, seleção dos dados, escolha das métricas e configuração dos modelos devem ser explicadas. O relatório deve permitir ao leitor compreender o trabalho e, na medida do possível, reproduzir a experiência.

## Apresentação oral

Cada aluno fará uma apresentação individual de **15 minutos**, seguida de perguntas. A apresentação deve resumir:

- a tarefa e a sua relevância;
- os dados e o pré-processamento;
- o modelo BERT e a baseline;
- a metodologia experimental;
- os resultados e a sua interpretação;
- as limitações e conclusões.

## Avaliação

| Critério | Peso |
|---|---:|
| Relevância do problema, da tarefa e das escolhas do projeto | 20% |
| Apresentação oral individual | 50% |
| Relatório técnico | 30% |
| **Total** | **100%** |

A classificação da apresentação considera a clareza, a organização, a compreensão do trabalho, a interpretação dos resultados e a capacidade de responder às perguntas. A classificação do relatório considera o rigor técnico, a qualidade da fundamentação e das referências, a descrição dos dados e métodos, a comparação com a baseline e a discussão crítica dos resultados.
