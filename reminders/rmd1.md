# Avaliação ordinal

## A crítica

O título promete "Avaliação **Ordinal**", mas a introdução não fala nem em níveis, nem em ordinalidade. É preciso justificar o tratamento ordinal: confundir o nível 1 com o 6 é mais grave que confundir o 3 com o 4, e uma classificação nominal ignora isso. Também é preciso confirmar que o método e as métricas são de fato ordinais. Se for só uma classificação nominal avaliada com acurácia, "ordinal" no título não se sustenta.

## Métodos

- **Classificação nominal (baseline):** softmax com entropia cruzada sobre os 6 níveis. O modelo trata os níveis como categorias sem ordem, então errar por 1 ou por 5 níveis custa o mesmo.
- **Regressão com limiares:** o modelo prevê um único valor contínuo, que é cortado em níveis por limiares fixos ou aprendidos. É simples e respeita a ordem.
- **CORAL** (Cao et al., 2020): decompõe o problema em K−1 tarefas binárias do tipo "o nível é maior que k?". Os classificadores compartilham pesos e têm vieses diferentes, o que garante previsões consistentes (monótonas).
- **CORN** (Shi et al., 2023): também usa K−1 tarefas binárias, mas modela probabilidades condicionais. Garante a consistência sem exigir pesos compartilhados e costuma ser mais flexível que o CORAL.
- **Perdas ordinais sobre o softmax:** mantém a cabeça de classificação e muda só a perda, por exemplo com rótulos suavizados que dão mais peso a níveis vizinhos ou com entropia cruzada ponderada pela distância.

## Métricas

- **QWK** (*Quadratic Weighted Kappa*): é a métrica padrão para avaliação ordinal. Mede a concordância com o avaliador humano e penaliza mais os erros distantes.
- **MAE** em níveis: mostra, em média, a quantos níveis de distância o modelo erra. É fácil de interpretar para professores.
- **Acurácia adjacente (±1):** proporção de previsões no nível certo ou num vizinho.
- **Acurácia exata e F1-macro:** valem como complemento, mas sozinhas não sustentam o "ordinal" do título.

**Número de classes:** se algum pipeline agrupa níveis (por exemplo, 6 → 3), as métricas ordinais deixam de ser comparáveis diretamente entre pipelines com números de classes diferentes. É preciso explicar como essa comparação é feita.

## Onde escrever no artigo

### 1. Introdução: o *porquê*, em 2 ou 3 frases
Entre o parágrafo sobre os trabalhos com Wav2Vec/Whisper e o das limitações. Ali se diz que:
- o trabalho avalia **níveis** de leitura, e não WCPM;
- esses níveis têm uma **ordem natural**, então errar por um nível é menos grave que errar por cinco.

Sem nome de método nem de métrica, só a motivação. É isso que justifica o "Ordinal" do título logo de cara.

### 2. Trabalhos Relacionados: contexto, opcional e curto
Uma frase ou um parágrafo dizendo que a maioria dos trabalhos de ORF faz regressão de WCPM ou classificação nominal, e que abordagens ordinais (CORAL, CORN) existem, mas são pouco exploradas nesse domínio. Isso reforça a lacuna. Se faltar espaço, pode cortar.

### 3. Materiais e Métodos: o *como*, com todos os detalhes
- **Conjunto de Dados e Avaliação:** descreve os seis níveis (a escala da Herby) e as **métricas** (QWK como principal; MAE, acurácia adjacente e exata como complemento). Também é onde explicar o agrupamento de níveis quando o número de classes muda, e como pipelines com números de classes diferentes são comparados. Isso faz parte do protocolo de avaliação.
- **Modelos e Treinamento:** a **formulação ordinal**, ou seja, qual cabeça e qual perda (CORAL, CORN, regressão com limiares ou a classificação nominal como baseline). Se a comparação ordinal × nominal for uma das dimensões dos pipelines, ela entra junto com LoRA, descongelamento progressivo etc.

### Depois disso
- **Resultados:** as tabelas trazem QWK/MAE. Se ordinal × nominal for uma dimensão importante, talvez valha organizar os resultados por estratégia, e não só por modelo (XLS-R × Whisper), ou ter uma tabela que cruze as duas coisas.
- **Discussão:** comentar se a formulação ordinal ajudou e onde estão os erros, por exemplo se a maioria fica em ±1 nível.
