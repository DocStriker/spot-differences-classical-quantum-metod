# Jogo dos 7 erros: visão computacional clássica vs. algoritmo quântico

Estudo de **visão computacional** sobre a identificação de diferenças entre duas imagens, com duas abordagens:

- **Clássica:** alinhamento, diferença de cor tolerante a deslocamentos, limiarização, morfologia, componentes conectados e círculos nas diferenças.
- **Quântica (estudo adicional):** codificação **FRQI** das imagens e comparação por blocos com o **swap test**, simulada no Qiskit.

O objetivo é entender o que cada algoritmo faz, em imagens pequenas e em imagens reais, e comparar as duas abordagens com honestidade, inclusive onde a versão quântica **não** traz vantagem.

> Autor: **Jonas Alaf da Silva**

## Notebooks

| # | Notebook | O que faz | Colab |
|---|----------|-----------|-------|
| 1 | [`spot_diff_class_quant_part_1_revisado.ipynb`](notebooks/spot_diff_class_quant_part_1_revisado.ipynb) | Imagem de 8×8 pixels criada à mão. Mostra cada operação passo a passo, com as contas feitas em pixels reais, e a versão quântica (FRQI + swap test) com análise de custo. | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1zuO9m9iB5RS6DUu0aK_PN1Qt1lrzYG6r?usp=sharing) |
| 2 | [`spot_diff_class_quant_part_2_revisado.ipynb`](notebooks/spot_diff_class_quant_part_2_revisado.ipynb) | Imagem real (quadrinho baixado de um site, 882×540) e foto escaneada de um "Jogo dos 7 erros" impresso. Pipeline completo, detector de nuvens, validação humana e a parte quântica aplicada ao quadrinho. | [![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1uV25ev7w1ybIMlFZBrXC5kgnH4SzYFdm?usp=sharing) |

## Resultados

![Resultado: círculos nas diferenças](images/differences_circled.png)
![Resultado: círculos nas diferenças](images/jogo7erros_circulado.jpg)

| Cenário | Clássico | Quântico (FRQI + swap test) |
|---|---|---|
| Quadro 8×8 (2 diferenças) | Encontra as 2 diferenças (diferença absoluta) | Encontra as 2, com blocos 2×2 |
| Quadrinho 882×540 (6 diferenças) | Encontra as 6 e circula cada uma | Localiza as regiões por blocos de 24×24 |
| Foto de papel impresso (7 diferenças) | Encontra as 7 (com detector de nuvens e 1 descarte manual) | Inviável: ruído da foto e custo de carregar a imagem |

**Conclusão principal:** a abordagem clássica é mais simples, mais rápida e mais precisa. A quântica funciona como exercício didático em imagens digitais já alinhadas, mas **não tem vantagem**: só *carregar* a imagem no estado quântico já custa uma operação por pixel, e o ruído de amostragem (*shot noise*) exige milhares de execuções por bloco.

## Como o método funciona

### Pipeline clássico
1. **Alinhamento:** ECC (afim) para imagens digitais; em fotos, homografia (SIFT + RANSAC) e depois fluxo óptico denso (DIS) muito suavizado para corrigir a dobra do papel.
2. **Diferença tolerante no espaço Lab:** para cada pixel de A, procura o pixel mais parecido em uma vizinhança ±r de B (e vice-versa). Contornos levemente deslocados somem; objetos que mudaram ficam.
3. **Máscara:** limiar de Otsu, abertura e fechamento morfológicos.
4. **Regiões:** componentes conectados, fusão dos mais próximos, ranking e `minEnclosingCircle` para desenhar os círculos.
5. **Só na foto:** correção de iluminação, igualar cores entre os painéis, detector de nuvens (manchas grandes e de baixo contraste) e validação humana para descartar falsos positivos, como um risco no papel.

### Versão quântica
- **FRQI:** cada pixel vira um ângulo `θ = (cinza/255)·π/2`, e a imagem vira o estado `|I⟩ = 1/√N · Σ (cos θᵢ|0⟩ + sin θᵢ|1⟩) ⊗ |i⟩`.
- **Swap test:** um qubit ancila compara dois blocos. `⟨A|B⟩ = (1/N) Σ cos(θᴬᵢ − θᴮᵢ)`, `P(0) = (1 + |⟨A|B⟩|²)/2` e a nota de diferença é `s = 2(1 − P(0))`.
- **Por blocos:** um swap test por bloco gera um mapa de notas, que vira máscara e círculos, como no método clássico.
- **Custo:** análise de qubits, portas, shots e do ruído estatístico.

## Como executar

**No Google Colab (mais simples):** clique nos botões acima. As bibliotecas de visão são instaladas automaticamente; o notebook instala o Qiskit se faltar.

**Localmente:**
```bash
git clone https://github.com/DocStriker/spot-differences-classical-quantum-metod.git
cd spot-differences-classical-quantum-metod
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

### Sobre as imagens
Os dados **não estão no repositório**, porque as imagens pertencem a terceiros:
- **Notebook 1:** a imagem 8×8 é gerada por código, sem arquivos externos.
- **Notebook 2, Parte 1:** o quadrinho é baixado automaticamente do site Sly Lock Fox (`data/original/`).
- **Notebook 2, Parte 2:** é preciso fornecer a foto de um "Jogo dos 7 erros" em `data/original/jogo7erros.jpg`. No Colab, o notebook abre uma caixa de upload. A foto usada no estudo foi digitalizada com o CamScanner e se encontra na pasta raíz do repositório.

## Estrutura do repositório
```
.
├── README.md
├── requirements.txt
├── .gitignore
├── qiskit_spotdiff.jpg 
├── notebooks/
│   ├── spot_diff_class_quant_part_1_revisado.ipynb
│   └── spot_diff_class_quant_part_2_revisado.ipynb
└── images/
    ├── diff_heatmap.png
    ├── diff_mask.png
    ├── differences_circled.png
    ├── differences_circled_quantum.png
    ├── jogo7erros.jpg
    ├── jogo7erros_circulado.jpg
    ├── original.png
    ├── panel_1.png
    ├── panel_2.png
    ├── quadro1.png
    └── quadro2.png
```

## Tecnologias
Python, NumPy, OpenCV, Matplotlib, Qiskit e Qiskit Aer.

## Declaração de uso de IA
Este projeto foi desenvolvido com o apoio de ferramentas de inteligência artificial generativa. O **Gemini** (Google) foi usado como apoio na criação da maior parte dos notebooks, e o **Claude** (Anthropic) apoiou o desenvolvimento de algumas funções. Todo o conteúdo foi revisado, testado e adaptado pelo autor. As referências bibliográficas estão na última célula de cada notebook.

## Referências principais
- Le, Dong e Hirota (2011). *A flexible representation of quantum images* (FRQI). Quantum Information Processing.
- Buhrman, Cleve, Watrous e de Wolf (2001). *Quantum fingerprinting* (swap test). Physical Review Letters.
- Evangelidis e Psarakis (2008). *Parametric image alignment using ECC maximization*. IEEE TPAMI.
- Otsu (1979). *A threshold selection method from gray-level histograms*. IEEE SMC.
- Lowe (2004). *Distinctive image features from scale-invariant keypoints* (SIFT). IJCV.

A lista completa está na última célula de cada notebook.

## Direitos das imagens
O quadrinho "Sly Lock Fox" e o jogo impresso pertencem aos seus respectivos autores. Eles são usados aqui apenas para fins educacionais e não são redistribuídos neste repositório.

## Licença
O código e os textos deste repositório estão sob a licença [MIT](LICENSE). A licença não cobre as imagens de terceiros.
