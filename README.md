# Trabalho 2 — Introdução ao Processamento de Imagens (2026/2)

**Universidade Federal de Mato Grosso (UFMT) — Campus Universitário do Araguaia**
**Curso:** Bacharelado em Ciência da Computação

## Integrantes

- Anna Bheatryz Martins dos Santos
- Fernanda Lima de Souza
- Mariana Sanchez Pedroni

## Conteúdo da entrega

```
trabalho2-ipi/
├── README.md
├── trabalho.ipynb              # todo o código (atividades 2.1 e 2.2)
└── images/
    ├── img_frequencia.png      # 2.1  Fourier e filtragem
    ├── img_erosao.png          # 2.2  erosão
    ├── img_dilatacao.png       # 2.2  dilatação
    ├── img_abertura.png        # 2.2  abertura
    ├── img_fechamento.png      # 2.2  fechamento
    ├── img_contorno.png        # 2.2  extração de contornos
    ├── img_buracos.png         # 2.2  preenchimento de buracos
    ├── img_conectados2.png     # 2.2  componentes conectados (exemplo 1)
    └── img_conectados3.png     # 2.2  componentes conectados (exemplo 2)
```

## Dependências

- Python 3.10 ou superior
- [OpenCV](https://pypi.org/project/opencv-python/) (`opencv-python`); testado com a versão 5.0.0
- NumPy
- Matplotlib
- Jupyter Notebook ou JupyterLab, ou o VS Code com a extensão Jupyter

Instalação:

```bash
pip install opencv-python numpy matplotlib notebook
```

## Como executar

1. Coloque o `trabalho.ipynb` e todas as imagens `.png` na mesma pasta.
2. Abra um terminal nessa pasta e inicie o Jupyter:
   ```bash
   jupyter notebook trabalho.ipynb
   ```
3. Execute todas as células em ordem pelo menu **Kernel → Restart & Run All** (no VS Code: **Restart** e depois **Run All**).

Cada célula carrega as imagens que usa. Assim, os resultados não dependem de variáveis que ficaram na memória de execuções anteriores.

Para testar outro parâmetro durante a apresentação, basta alterar as variáveis indicadas nas tabelas abaixo e executar a célula de novo.

## Organização por método

### 2.1 — Transformada de Fourier e filtragem no domínio da frequência

Imagem: `img_frequencia.png`, carregada em escala de cinza (`M × N`).

| Etapa | O que é feito | Parâmetros |
|---|---|---|
| Padding | Imagem expandida para `P × Q` com zeros, para evitar o erro de *wraparound* | `P = 2M`, `Q = 2N` |
| Centralização | Componente DC levada ao centro do espectro | `np.fft.fftshift` |
| DFT 2D | Espectro de magnitude exibido em escala logarítmica | `log(1 + \|F(u,v)\|)` |
| Passa-baixas | Filtro gaussiano, comparando duas frequências de corte | `D0_BAIXA_A = 60`, `D0_BAIXA_B = 250` |
| Passa-altas | Filtro gaussiano (`1 − passa-baixas`) | `D0_ALTO = 30` |
| IDFT | Descentralização, transformada inversa, parte real e recorte para `M × N` | — |

Os resultados mostram a imagem original, os filtros, os espectros filtrados e as imagens reconstruídas. Há também uma verificação de reconstrução sem filtro (`H = 1`), que deve devolver a imagem original.

### 2.2 — Morfologia matemática

Elementos estruturantes (EE) criados com `cv2.getStructuringElement` nos formatos `quadrado` (`MORPH_RECT`), `cruz` (`MORPH_CROSS`) e `elipse` (`MORPH_ELLIPSE`).

| Método | Imagem | Elementos estruturantes comparados | Variável |
|---|---|---|---|
| Erosão | `img_erosao.png` | elipse 17×17 × quadrado 17×17 | `tam_ee_erosao` |
| Dilatação | `img_dilatacao.png` | quadrado 11×11 × elipse 11×11 | `tam_ee_dilatacao` |
| Abertura | `img_abertura.png` | elipse 100×100 × quadrado 100×100 | `tam_ee_abertura` |
| Fechamento | `img_fechamento.png` | elipse 50×50 × quadrado 50×50 | `tam_ee_fechamento` |
| Extração de contornos (`A − (A ⊖ B)`) | `img_contorno.png` | elipse 17×17 × quadrado 17×17 | — |
| Preenchimento de buracos | `img_buracos.png` | cruz 3×3 | `EE_B` |
| Componentes conectados (exemplo 1) | `img_conectados2.png` | quadrado 3×3 (8-vizinhança) | `EE_C` |
| Componentes conectados (exemplo 2) | `img_conectados3.png` | elipse 3×3 (equivale à cruz, 4-vizinhança) | `EE_C2` |

**Preenchimento de buracos e componentes conectados** usam dilatação condicional, `X_k = (X_{k-1} ⊕ B) ∩ M`, repetida até `X_k = X_{k-1}`:

- **Preenchimento:** máscara `M = Aᶜ`. As sementes são colocadas automaticamente, um pixel em cada região de fundo que não toca a borda da imagem. O resultado é `A ∪ X`.
- **Componentes conectados:** máscara `M = A`. A semente é o primeiro pixel branco ainda não extraído. Cada componente encontrado é removido da imagem, e o processo se repete até não sobrar nenhum pixel branco.

Para esses dois métodos, o notebook mostra a máscara, as sementes, iterações intermediárias, o estado estável, a região preenchida ou recuperada e o resultado final. Os componentes aparecem coloridos com o mapa `nipy_spectral` do Matplotlib, apenas para visualização.

## Fontes utilizadas

- https://medium.com/@anshul16/erosion-morphological-operation-image-processing-18537f7c66cd
- https://medium.com/@anshul16/dilation-morphological-operation-image-processing-82d16a619f59
- https://medium.com/@anshul16/opening-morphological-operation-image-processing-bbdbe210e3bc
- https://medium.com/@anshul16/closing-morphological-operation-image-processing-59a0ef6210e3
- https://scipy-lectures.org/packages/scikit-image/auto_examples/plot_labels.html
- https://iq.opengenus.org/connected-component-labeling/#gsc.tab=0