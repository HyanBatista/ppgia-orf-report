# Revisão das contribuições

As contribuições listadas no fim da introdução foram comparadas com os trabalhos relacionados. Este lembrete registra o que mudou e por quê.

## O que mudou

| Antes | Depois |
|---|---|
| (i) **um modelo** de avaliação ordinal, baseado em *speech encoders*, que **dispensa decodificador textual** e é ajustado com fala infantil | (i) **uma abordagem** de avaliação ordinal da fluência de crianças do 1º ao 3º ano **em português brasileiro**, com encoders **adaptados ao idioma**, que classifica **direto do áudio, sem transcrição** |
| (ii) estratégia de **adaptação progressiva com LoRA** como contribuição própria | Incorporada à nova (ii) como **uma das estratégias comparadas** |
| (iii) análise comparativa de "estratégias de ajuste fino" | (ii) análise comparativa entre **Whisper × XLSR-53** e entre **profundidades de adaptação** (estágios A, B e C) |
| Objetivo: "descongelamento progressivo" | Objetivo: "**adaptação progressiva**" |
| Chevtchenko et al. (2025) não era citado | Citado na subseção 2.2 e no posicionamento, ao lado de Vaidya et al. |

## Por quê

### Contribuição (i): o que é novo é a combinação
- **Avaliar direto do áudio, sem decodificador, não é novidade.** Vaidya et al. (2024) já ajustaram o Wav2Vec 2.0 para fluência de leitura infantil sem transcrição, e Chevtchenko et al. (2025) avaliaram leitura infantil em xhosa de ponta a ponta com wav2vec 2.0, HuBERT e Whisper.
- **A formulação ordinal com representações autossupervisionadas também já existe**, mas na proficiência oral de adultos em segunda língua (Lo et al., 2025).
- **O inédito é a combinação:** ordinal + crianças do 1º ao 3º ano + português brasileiro + Whisper/XLSR-53 adaptados ao português. Os trabalhos brasileiros usam transcrição, e Rodrigues & Ribeiro (2026) trabalham com palavras isoladas.
- **"Modelo" → "abordagem":** "um modelo" como contribuição sugere um artefato disponibilizado. Como os pesos não são publicados, "abordagem" é mais preciso.

### Contribuição (ii) antiga: falta evidência para uma contribuição própria
- **As peças já existem:** adaptar do topo para baixo (ULMFiT, FUN with Fisher, PART, MOSS-Speech) e incorporar o LoRA e recomeçar (ReLoRA, COLA). A combinação é nossa, mas é incremental.
- **Faltam comparações.** Uma estratégia declarada como contribuição precisa mostrar que supera a alternativa óbvia, e não comparamos com:
  1. LoRA nas 8 camadas superiores **desde o início**, sem progressão;
  2. ajuste fino completo ou descongelamento de verdade.
- **Os resultados não mostram ganho:** pela Tabela de estágios (QWK de validação), as diferenças entre os estágios A, B e C ficaram abaixo do desvio entre sementes nos dois codificadores (XLSR-53: 0,818 → 0,817 → 0,825; Whisper: 0,857 → 0,862 → 0,855). A observação anterior, de que "o XLSR-53 melhorou até o estágio C", não se confirmou nesses dados.
- **Decisão:** rebaixar a estratégia para "uma das estratégias comparadas", o que é honesto com a evidência disponível.

### Contribuição (iii) antiga: prometia mais do que a metodologia entrega
- A metodologia compara **2 encoders × 3 estágios**, e não um leque amplo de "estratégias de ajuste fino". O resumo antigo falava em 8 *pipelines*, que não aparecem mais.
- Fan et al. (2024) e Rolland & Abad (2024) já comparam estratégias de ajuste eficiente de forma ampla, mas para ASR. A novidade aqui é fazer isso para **avaliação de fluência em português brasileiro**.

### Objetivo: "descongelamento" era impreciso
- Os pesos dos encoders não são descongelados: os adaptadores LoRA são treinados e incorporados a cada estágio. "Adaptação progressiva" é o termo correto e é o que a metodologia usa.

### Chevtchenko et al. (2025)
- É um trabalho próximo (avaliação de leitura infantil direto do áudio, com os mesmos modelos). Um revisor da área pode conhecê-lo, e é melhor que ele já apareça no texto.

## Pendente
- [ ] **Rodar LoRA nas 8 camadas desde o início, sem progressão**, para os dois encoders e as três sementes. Se a adaptação progressiva vencer, ela volta a ser uma contribuição própria.
- [ ] Na Discussão, comparar os estágios A, B e C nos dois encoders e registrar a falta das comparações acima como limitação. Há um lembrete com as duas explicações possíveis (codificadores já adequados × poucos dados) na seção de Discussão do `main.tex`.
- [ ] Conferir de onde veio a observação de que "o XLSR-53 melhorou até o estágio C" (outra métrica? teste em vez de validação? melhor semente?), já que a Tabela de estágios não a confirma.
- [ ] Trocar a referência de Chevtchenko et al. pela versão publicada nos anais do AIED 2025, se houver.
- [ ] Atualizar o resumo, que ainda fala em "ajuste fine com LoRA e descongelamento progressivo".
