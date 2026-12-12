## 8. Resultados experimentais, discussão e conclusão

### Desenvolvimento: comparação A/B

Foram avaliadas duas parametrizações nos mesmos dez vídeos de desenvolvimento. A configuração B incorporou as sugestões de João (S_MAX 85, V_MIN 70, V_MAX 235, histórico MOG2 500, limiar de variância 16 e sombras desativadas), mantendo a dessaturação e a estrutura da implementação integrada. Ambas produziram F1 de 75,00% para HSV e 92,31% para cada método com MOG2, após calibração individual. O F1 médio foi 86,54% em ambas. Em conformidade com o critério previamente definido, adotou-se A em caso de empate. A alteração do limiar calibrado do método 2 de 0,50 para 0,75 em B evidencia que métricas iguais não implicam pontuações iguais. Os tempos de execução de B foram ligeiramente menores nos métodos com MOG2, mas não houve repetições suficientes para estabelecer uma diferença confiável.

### Teste independente: 12 vídeos

| Método (limiar calibrado) | TP | TN | FP | FN | Precision | Recall | Especificidade | F1 | Acurácia | ms/frame |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| HSV (0,75) | 7 | 0 | 5 | 0 | 58,33% | 100% | 0% | 73,68% | 58,33% | 1,924 |
| HSV + MOG2 (0,50) | 7 | 0 | 5 | 0 | 58,33% | 100% | 0% | 73,68% | 58,33% | 14,860 |
| HSV + MOG2 + temporal (0,50) | 7 | 2 | 3 | 0 | 70,00% | 100% | 40,00% | 82,35% | 75,00% | 15,897 |

Com o limiar comum de 0,05, todos os métodos classificaram os 12 vídeos como positivos, obtendo F1 de 73,68% e especificidade zero. Portanto, a vantagem da abordagem temporal no teste apareceu com o limiar calibrado, não com o limiar comum de 5%.

O HSV sinalizou todos os 2.176 frames avaliados no teste. O método 2 sinalizou 1.851 e o método 3, 1.696. Embora o MOG2 com dessaturação tenha reduzido o número de frames candidatos, essa redução não foi suficiente para alterar as decisões por vídeo em relação ao HSV. A especificidade de 75% observada no desenvolvimento para o método 2 caiu para zero no teste, mostrando capacidade limitada de generalização na amostra.

A análise temporal reduziu os falsos positivos de cinco para três, uma redução relativa de 40%, mantendo os sete vídeos positivos corretamente classificados. O F1 passou de 73,68% para 82,35% (+8,67 pontos percentuais) e a acurácia de 58,33% para 75% (+16,67 pontos percentuais). Como os métodos 2 e 3 utilizaram o mesmo limiar de 0,50, a diferença entre eles nessa configuração pode ser associada à adição da persistência espacial-temporal.

Nos vídeos negativos `testneg01.807.avi` e `testneg02.808.avi`, a fração de frames candidatos caiu, respectivamente, de 60,87% para 47,83% e de 61,54% para 38,46%. Ambos passaram a ser corretamente classificados pelo método temporal. Os três negativos restantes (`testneg06.812.avi`, `testneg08.814.avi`, `testneg09.815.avi`) ainda foram classificados como positivos.

### Demonstrações e custo computacional

As demonstrações selecionam o primeiro positivo e o primeiro negativo do desenvolvimento, em ordem do manifesto. No vídeo negativo `testneg03.809.avi`, observa-se que objetos e pessoas em movimento (inclusive a bolsa transportada por uma pessoa) geram caixas candidatas. O HSV sinaliza 100% dos frames avaliados, o método 2 sinaliza 46,67% e o temporal 26,67%. No vídeo positivo `testpos03.819.avi`, os métodos sinalizam 100%, 100% e 91,26%, respectivamente. Esses exemplos ilustram a redução de candidatos, não demonstram precisão espacial.

Os tempos médios no teste foram 1,924 ms (HSV), 14,860 ms (HSV + MOG2) e 15,897 ms (temporal), equivalentes a aproximadamente 519,78, 67,30 e 62,91 frames/s de processamento. A etapa temporal acrescentou cerca de 1,04 ms/frame ao método 2 (7%); os valores não representam a execução completa em tempo real, pois excluem I/O e outras operações.

### Limitações e trabalhos futuros

- O conjunto de teste contém somente 12 vídeos, dos quais cinco negativos; cada negativo altera a especificidade em 20 pontos percentuais. Não é possível extrapolar o resultado para ambientes reais em geral.
- Os rótulos são por vídeo, não por região ou instante. O recall de 100% não implica identificação correta de todas as regiões de fumaça ou detecção de seu início. As caixas são candidatas, sem IoU validado.
- A taxa de falsos positivos do melhor método ainda é 60%; não seria adequado utilizá-lo como sistema de segurança autônomo.
- A baixa saturação pode confundir fumaça com objetos neutros. A dessaturação pode falhar sobre fundos cinzentos, e a subtração de fundo é sensível a movimento da câmera, iluminação e objetos em movimento. A persistência não distingue por si só fumaça de todos os objetos persistentes.
- Há vídeos com textos e marcações já sobrepostos, incluindo o positivo 05; a normalização com H.264 também pode introduzir alterações. Não foi realizado um estudo específico do efeito desses fatores.
- Trabalhos futuros: aumentar e diversificar o conjunto de dados, obter anotações espaciais e temporais, tratar o movimento da câmera, estudar características de textura/contraste e medir falsos alarmes e atraso de detecção em uma avaliação realmente temporal.

### Conclusão

A implementação demonstra como operações clássicas de visão computacional podem ser combinadas para identificar regiões candidatas a fumaça em vídeo. A segmentação por cor isolada não discriminou os vídeos negativos. No conjunto de teste, a adição de persistência espacial-temporal à modelagem de fundo com dessaturação melhorou a classificação, reduzindo dois dos cinco falsos positivos sem perder positivos, ao custo de aproximadamente 1 ms adicional por frame. O resultado apoia a utilidade da informação temporal nas condições experimentais adotadas, mas o número de falsos alarmes restantes e a pequena amostra impedem tratar o protótipo como detector confiável para segurança real.
