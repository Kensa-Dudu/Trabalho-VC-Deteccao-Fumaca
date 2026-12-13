# Detecção de fumaça em vídeos — FIRESENSE

Trabalho final de Visão Computacional — Universidade Federal de Goiás (2026/2).

**Equipe:** Eduardo, João e Pedro.

## Objetivo

Comparar métodos clássicos para identificação de regiões candidatas a fumaça e classificação de vídeos com ou sem fumaça. A aplicação gera painéis de vídeo com o original e as caixas candidatas de três métodos:

1. HSV: segmentação por saturação e intensidade, suavização Gaussiana e morfologia.
2. HSV + MOG2: modelagem adaptativa do fundo, dessaturação e filtragem de primeiro plano.
3. HSV + MOG2 + temporal: persistência das regiões candidatas em uma grade espacial.

Não há treinamento de redes neurais. Trata-se de um protótipo acadêmico, não um alarme de segurança certificado.

## Resultados

A base FIRESENSE contém 22 vídeos (13 com fumaça e 9 sem), totalizando aproximadamente 13,9 minutos. Foram utilizados 10 vídeos para desenvolvimento e calibração e 12 para teste independente. Dois vídeos da mesma cena identificada foram mantidos no desenvolvimento. A configuração A foi escolhida após empate com a configuração B no F1 médio de desenvolvimento (86,54%).

Resultados reais no teste, com os limiares calibrados:

| Método | Limiar | TP | TN | FP | FN | Precision | Recall | Especificidade | F1 | Acurácia | ms/frame |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| HSV | 0,75 | 7 | 0 | 5 | 0 | 58,33% | 100% | 0% | 73,68% | 58,33% | 1,924 |
| HSV + MOG2 | 0,50 | 7 | 0 | 5 | 0 | 58,33% | 100% | 0% | 73,68% | 58,33% | 14,860 |
| HSV + MOG2 + temporal | 0,50 | 7 | 2 | 3 | 0 | 70,00% | 100% | 40,00% | 82,35% | 75,00% | 15,897 |

![Métricas do conjunto de teste](resultados/metricas_teste.png)

A persistência temporal reduziu de cinco para três os falsos positivos (redução relativa de 40%), sem perder nenhum dos sete vídeos positivos. Com o limiar comum de 5%, todos os métodos classificaram todos os vídeos como positivos. O desempenho continua limitado: o melhor método errou três dos cinco negativos. As métricas são por vídeo; não validam as caixas nem o tempo até o surgimento da fumaça.

Demonstrações produzidas pela equipe, com exemplos do desenvolvimento: [vídeo com fumaça](resultados/demo_testpos03.819.mp4) e [vídeo sem fumaça](resultados/demo_testneg03.809.mp4). As caixas indicam regiões candidatas, não anotações de referência.

## Como executar

Recomenda-se Google Colab em CPU. Abra `deteccao_fumaca-Eduardo-Pedro-Joao.ipynb` no Colab (Arquivo → Fazer upload de notebook). Dependências: Python 3, OpenCV, NumPy, pandas, Matplotlib, tqdm, IPython e FFmpeg (com ffprobe e libx264).

- As bibliotecas normalmente estão presentes no Colab. Caso necessário: `pip install -r requirements.txt`. FFmpeg precisa estar instalado separadamente no ambiente.
- Baixe **smoke_videos.1407.zip** (197,6 MB) da [página oficial do FIRESENSE](https://zenodo.org/records/836749). O notebook tenta baixar automaticamente. Se o Zenodo retornar HTTP 403, use o navegador para baixar o ZIP e envie-o diretamente para `/content` na aba Arquivos do Colab, ou informe o caminho em `LOCAL_ZIP`. Não extraia manualmente.
- Execute as seções 1, 2, 2A, 2.1 e 2.2. O código verifica MD5, converte os AVI para MP4/H.264 com FFmpeg e gera o manifesto. Essa conversão contorna a incompatibilidade de leitura observada durante o desenvolvimento.
- Execute a seção 3 (detectores), 4.0 (calibração) e 4.0.1 (comparação A/B). Mantenha a varredura extensa da seção 4.1 desligada. O experimento original utiliza A.
- Na seção 5, habilite `RUN_TEST=True` e execute para reproduzir o teste final. Na seção 6, habilite `RUN_DEMO=True` e execute para gerar os dois painéis demonstrativos. Na seção 7, habilite `EXPORT=True` para exportar os resultados.
- Se o ambiente reiniciar, execute as células de configuração novamente; os arquivos temporários do Colab podem ser perdidos.

Os CSV, gráficos e vídeos já produzidos na execução real da equipe estão em `resultados/`. Os tempos podem variar conforme o ambiente. O notebook incluído contém a implementação completa, a fundamentação teórica, os resultados experimentais, os gráficos e os vídeos demonstrativos. O código permite reproduzir os experimentos realizados.

## Estrutura

```text
├── README.md
├── requirements.txt
├── .gitignore
├── deteccao_fumaca-Eduardo-Pedro-Joao.ipynb
├── docs/
│   ├── fundamentacao.md
│   └── resultados_e_conclusao.md
├── dados/README.md
├── resultados/
│   ├── manifest.csv
│   ├── configuracao.json
│   ├── comparacao_configuracoes_dev.csv
│   ├── metricas_teste.csv
│   ├── predicoes_teste.csv
│   ├── metricas_teste.png
│   └── arquivos complementares e vídeos demonstrativos
└── apresentacao/link_video.md
```

## Documentação e limitações

- [Fundamentação teórica e metodologia](docs/fundamentacao.md)
- [Análise dos resultados e conclusão](docs/resultados_e_conclusao.md)

O conjunto é pequeno, possui rótulos por vídeo e possíveis cenas correlacionadas. Há vídeos com marcações preexistentes e diferenças de iluminação, movimento e codec. O FPS reportado mede o processamento dos algoritmos, sem incluir decodificação ou escrita. Não se deve extrapolar os resultados para aplicações reais de segurança.

## Dados e referências

GRAMMALIDIS, N.; DIMITROPOULOS, K.; CETIN, E. *FIRESENSE database of videos for flame and smoke detection*. Zenodo, 2017. DOI: https://doi.org/10.5281/zenodo.836749. Licença CC BY 4.0. As demonstrações são adaptações de vídeos dessa base, com normalização de codec, amostragem e sobreposição de caixas e títulos. O dataset completo não é redistribuído neste repositório.

ZIVKOVIC, Z. *Improved adaptive Gaussian mixture model for background subtraction*. ICPR, 2004. DOI: https://doi.org/10.1109/ICPR.2004.1333992.

[Documentação OpenCV — Background Subtraction](https://docs.opencv.org/4.12.0/de/df4/tutorial_js_bg_subtraction.html).

## Apresentação

[Link da apresentação da equipe](apresentacao/link_video.md).
