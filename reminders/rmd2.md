## O problema

O *evaluation split* tem cerca de **190 crianças**. O Whisper **com texto** teve QWK **0,880** e **sem texto** teve **0,814**. A diferença foi de **+0,066**.

Só que essas 190 crianças são uma amostra. Com outras 190, a diferença poderia ser +0,04 ou +0,09. A pergunta que importa é: **essa vantagem é real ou foi sorte de quais crianças caíram no teste?**

## Bootstrap: simular "outras amostras"

Não temos como gravar outras 190 crianças, então o bootstrap simula isso com as que já temos:

1. **Sorteia** 190 crianças com reposição das 190 do teste. Algumas saem duas vezes e outras ficam de fora, o que forma uma "turma alternativa".
2. **Calcula** o QWK dos dois modelos nessa turma e anota a diferença.
3. **Repete** 2.000 vezes.

No fim, temos 2.000 diferenças, por exemplo +0,05, +0,08, +0,06, +0,07 e assim por diante. Elas mostram quanto o resultado varia só por causa de quais crianças estão no teste.

Dois detalhes do nosso caso:

- **Pareado:** em cada sorteio, os dois modelos são avaliados nas mesmas crianças, para comparar de forma justa.
- **Por criança:** sorteamos crianças, não gravações, porque gravações da mesma criança se parecem entre si e não podem ser tratadas como independentes.

## Intervalo de confiança: o resumo dessas 2.000 diferenças

Ordenamos as 2.000 diferenças, descartamos os 2,5% menores e os 2,5% maiores e ficamos com a faixa do meio. Essa faixa é o **intervalo de confiança de 95%**. Por exemplo:

```
diferença = +0,066, IC 95% [+0,03; +0,10]
```

A leitura é:

> "A vantagem estimada é 0,066, e valores entre 0,03 e 0,10 são plausíveis."

## Como interpretar

| Intervalo | Exemplo | Leitura |
|---|---|---|
| **Não inclui o zero** | [+0,03; +0,10] | Mesmo nos piores sorteios o texto ajudou, então a vantagem é confiável. Foi o que aconteceu nas 6 comparações com e sem texto. |
| **Inclui o zero** | [−0,02; +0,05] | Em alguns sorteios o outro modelo ganhou, então não dá para afirmar que um é melhor que o outro. |

## Em uma frase

O bootstrap refaz o teste milhares de vezes com turmas sorteadas, e o intervalo de confiança mostra a faixa onde a diferença real provavelmente está.
