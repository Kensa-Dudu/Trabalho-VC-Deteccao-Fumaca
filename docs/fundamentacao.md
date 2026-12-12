## Fundamentação teórica e objetivo

O objetivo é investigar a identificação de fumaça em vídeos RGB por meio de três abordagens clássicas e incrementais: segmentação cromática, combinação com modelagem de fundo e dessaturação, e confirmação por persistência espacial e temporal. A aplicação produz caixas de regiões candidatas em cada frame e uma classificação binária do vídeo completo. Trata-se de um protótipo experimental de visão computacional, não de um sistema de alarme certificado.

### 1. Pré-processamento, HSV e segmentação

A conversão do BGR (ordem dos canais do OpenCV) para HSV separa matiz ($H$), saturação ($S$) e valor ($V$). Fumaça branca ou cinzenta tende a apresentar baixa saturação, embora isso também ocorra em objetos neutros e não seja uma propriedade universal da fumaça.

A filtragem Gaussiana suaviza o quadro antes da conversão:

$$I_s=G_\sigma*I,\qquad G_\sigma(x,y)=\frac{1}{2\pi\sigma^2}\exp\left(-\frac{x^2+y^2}{2\sigma^2}\right).$$

Utilizamos uma janela $5\times5$, com sigma determinado pelo OpenCV. Na convenção de HSV de 8 bits do OpenCV, $H\in[0,179]$ e $S,V\in[0,255]$. A máscara cromática inicial da configuração final é

$$M_c(x,y)=\mathbf{1}\{0\leq H\leq179,\ 0\leq S\leq105,\ 55\leq V\leq245\}.$$

Abertura (erosão seguida de dilatação) elimina componentes pequenos; fechamento (dilatação seguida de erosão) preenche pequenas lacunas. Utilizamos elemento estruturante elíptico $5\times5$, uma abertura e dois fechamentos na máscara cromática. O método HSV encontra contornos externos e caixas retangulares para contornos de área mínima de 250 pixels quadrados na resolução processada. Essa etapa relaciona-se aos conteúdos de espaços de cor, operações pontuais, binarização e filtragem.

### 2. Modelagem adaptativa do fundo (MOG2) e dessaturação

O MOG2 modela a distribuição temporal dos valores de cada pixel por uma mistura adaptativa de Gaussianas (Zivkovic, 2004; Zivkovic e van der Heijden, 2006). Uma representação simplificada é

$$p(X_t)=\sum_{k=1}^{K} w_{k,t}\mathcal{N}(X_t;\mu_{k,t},\Sigma_{k,t}),\qquad \sum_k w_{k,t}=1.$$

O modelo identifica pixels incompatíveis com o fundo estimado. Não se trata de fluxo óptico: ele estima primeiro plano, não vetores de velocidade. Utilizamos histórico 300, limiar de variância 25 e aprendizado automático durante o aquecimento inicial, seguido de taxa baixa (0,002 por amostra a 5 FPS, ajustada à frequência efetiva). A taxa baixa busca reduzir a absorção rápida de fumaça persistente pelo fundo.

A dessaturação compara a saturação atual com a do fundo estimado:

$$\Delta S=S_B-S_t,\qquad M_d=\mathbf{1}\{\Delta S\geq12\}.$$

A hipótese é que fumaça semitransparente pode reduzir a saturação do fundo colorido. Não se presume que toda fumaça tenha essa propriedade. Pixels marcados como sombra pelo MOG2 são aceitos quando também satisfazem o critério de dessaturação. A máscara de movimento é filtrada por mediana $5\times5$ e fechamento. Quando o fundo está disponível, a combinação é

$$M_2=\operatorname{limpeza}(M_c\land M_{\mathrm{mov}}\land M_d).$$

Caso não haja fundo estimado, o código combina as máscaras disponíveis. A limpeza utiliza abertura, fechamento e dilatação, seguidos da extração de contornos. A denominação abreviada "HSV + MOG2" nas tabelas inclui a dessaturação e o pós-processamento descritos.

### 3. Persistência espacial e temporal

O terceiro método reutiliza a saída do segundo sem atualizar o modelo MOG2 duas vezes no mesmo frame. Divide a máscara em uma grade de 12 linhas e 16 colunas. Para uma célula $C_{ij}$, define-se

$$a_t(i,j)=\mathbf{1}\left\{\frac{\sum_{(x,y)\in C_{ij}} M_2(x,y)}{|C_{ij}|}\geq0{,}12\right\},$$

onde a máscara é interpretada como binária (0 ou 1). A célula é persistente quando

$$p_t(i,j)=\mathbf{1}\left\{\sum_{k=0}^{11}a_{t-k}(i,j)\geq7\right\}.$$

A implementação armazena até 12 mapas de ocupação em uma fila. A 5 FPS, a janela corresponde aproximadamente a 2,4 segundos e a persistência nominal é de 7/12 (58,3%). O número de amostras é ajustado à frequência efetiva do vídeo. A máscara final é a interseção da máscara do método 2 no frame atual com a grade persistente. Isso rejeita alterações breves ou espacialmente instáveis, mas pode manter objetos não relacionados à fumaça que se movem lentamente ou permanecem na mesma região. Não há rastreamento explícito de objetos.

### 4. Metodologia experimental

Utilizamos a parte de fumaça do FIRESENSE (Grammalidis, Dimitropoulos e Cetin, 2017), com 22 vídeos (13 positivos e 9 negativos), totalizando aproximadamente 13,9 minutos. O ZIP oficial foi verificado por MD5. Os AVI foram convertidos para MP4/H.264 por FFmpeg, CRF 18, para compatibilidade de decodificação; a compressão pode alterar os pixels. Todos os métodos utilizaram os mesmos vídeos convertidos. A largura foi limitada a 480 pixels preservando proporções. A amostragem usa um passo inteiro aproximando 5 FPS, com exclusão do primeiro segundo da contabilização, mantendo o processamento do aquecimento.

A divisão estratificada por vídeo, com semente 42, utiliza 10 vídeos de desenvolvimento (6 positivos, 4 negativos) e 12 de teste (7 positivos, 5 negativos). Dois vídeos visualmente relacionados, `testpos06.822.avi` e `testpos07.823.avi`, foram mantidos no desenvolvimento. Outros vínculos entre cenas não podem ser descartados. Não houve divisão de frames do mesmo vídeo entre os conjuntos.

Um frame é candidato quando apresenta pelo menos uma caixa após a área mínima. Para um vídeo com $N$ frames avaliados, sua pontuação é

$$q=\frac{1}{N}\sum_{t=1}^{N}\mathbf{1}\{\text{existe caixa candidata no frame }t\}.$$

A decisão por vídeo é positiva se $q\geq\tau$. Comparamos um limiar comum $\tau=0{,}05$ e limiares calibrados separadamente no desenvolvimento (HSV: 0,75; HSV + MOG2: 0,50; temporal: 0,50). Os limiares foram escolhidos em uma grade discreta pelo maior F1, com desempate por especificidade e maior limiar. Duas configurações A/B foram comparadas apenas no desenvolvimento; a configuração A foi mantida pelo empate no F1 médio, conforme regra definida antes da comparação. O conjunto de teste não foi usado para seleção de parâmetros.

As métricas são calculadas por vídeo: $TP$ (positivo corretamente classificado), $TN$ (negativo corretamente classificado), $FP$ (negativo classificado como positivo), $FN$ (positivo classificado como negativo).

$$\mathrm{Precision}=\frac{TP}{TP+FP},\qquad \mathrm{Recall}=\frac{TP}{TP+FN}.$$
$$F_1=\frac{2TP}{2TP+FP+FN},\qquad \mathrm{Especificidade}=\frac{TN}{TN+FP}.$$
$$\mathrm{Acurácia}=\frac{TP+TN}{TP+TN+FP+FN},\qquad \mathrm{FPR}=\frac{FP}{FP+TN}.$$

O tempo médio é ponderado pelos frames avaliados e considera apenas o processamento dos métodos; no método 3, soma-se o custo do método 2 e do filtro temporal. Não inclui decodificação, redimensionamento, geração dos painéis e escrita. Seu inverso em segundos estima FPS de processamento, não a vazão completa da aplicação. Como a decisão por vídeo utiliza toda a sequência e os rótulos não são espaciais nem temporais, não medimos IoU, precisão de localização ou atraso de detecção do início da fumaça.

### Referências

- GRAMMALIDIS, N.; DIMITROPOULOS, K.; CETIN, E. *FIRESENSE database of videos for flame and smoke detection*. Zenodo, 2017. https://doi.org/10.5281/zenodo.836749 (CC BY 4.0).
- ZIVKOVIC, Z. *Improved adaptive Gaussian mixture model for background subtraction*. ICPR, 2004, v. 2, p. 28–31. https://doi.org/10.1109/ICPR.2004.1333992
- ZIVKOVIC, Z.; VAN DER HEIJDEN, F. *Efficient adaptive density estimation per image pixel for the task of background subtraction*. Pattern Recognition Letters, v. 27, n. 7, p. 773–780, 2006.
- OpenCV. *Background Subtraction*. https://docs.opencv.org/4.12.0/de/df4/tutorial_js_bg_subtraction.html
