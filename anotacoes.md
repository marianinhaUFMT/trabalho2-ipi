## Aula 11 - Segmentação

### Detector de Bordas de Canny

Dado que $f(x,y)$ denota a imagem de entrada e $G(x,y)$ denota a função Gaussiana:

$$G(x,y) = e^{-\frac{x^2 + y^2}{2\sigma^2}}$$

* **Correlação:** Passamos o kernel por todos os pixels da imagem, multiplicando os pesos do kernel pelos pixels correspondentes e somando os resultados. É usada para detectar padrões na imagem (template matching).
* **Convolução:** Processo semelhante à correlação, porém o kernel é rotacionado em $180^\circ$ antes da multiplicação e soma. É muito usada para aplicar filtros lineares e suavizar a imagem.

#### Cálculo do Gradiente (Filtro de Sobel)
O segundo passo do detector de Canny consiste em calcular a **magnitude** e a **orientação** do gradiente em todos os pontos da imagem suavizada $f_s(x,y)$:

$$M_s(x,y) = \|\nabla f_s(x,y)\| = \sqrt{g_x^2(x,y) + g_y^2(x,y)}$$

$$\alpha(x,y) = \tan^{-1}\left(\frac{g_y(x,y)}{g_x(x,y)}\right)$$

* O operador de **Sobel** gera duas respostas parciais: o gradiente horizontal ($g_x$) e o gradiente vertical ($g_y$).
* **Magnitude ($M_s$):** Indica o quanto a intensidade da imagem está variando (força da borda).
* **Orientação ($\alpha$):** Indica a direção perpendicular à borda (vetor normal).

#### Supressão de Não-Máximos (Afinamento de Cristas)
As bordas geradas pelo gradiente costumam ser largas ("cristas"). Para afiná-las a uma largura de apenas 1 pixel, aplicamos a supressão de não-máximos quantizando os ângulos em 4 direções principais (conforme ilustrado na imagem):

1. **Borda Horizontal** (normal vertical, entre $-22.5^\circ$ e $+22.5^\circ$ ou $-157.5^\circ$ e $+157.5^\circ$): duas orientações possíveis para a normal (para cima e para baixo).
2. **Borda Vertical** (normal horizontal, entre $+67.5^\circ$ e $+112.5^\circ$ ou $-67.5^\circ$ e $-112.5^\circ$).
3. **Borda a $+45^\circ$** (normal entre $+112.5^\circ$ e $+157.5^\circ$ ou $-22.5^\circ$ e $-67.5^\circ$).
4. **Borda a $-45^\circ$** (normal entre $+22.5^\circ$ e $+67.5^\circ$ ou $-112.5^\circ$ e $-157.5^\circ$).

![Imagem de bordas horizontais, verticais e 45 graus](https://datahacker.rs/wp-content/uploads/2025/11/zone_05_figure-14.jpg)

#### Resumo das Etapas de Canny
1. **Suavização** da imagem com filtro Gaussiano (redução de ruído).
2. **Cálculo do gradiente** da imagem com filtro de Sobel (gera bordas largas).
3. **Supressão de não-máximos** (afina as cristas mantendo apenas os máximos locais na direção do gradiente).
4. **Limiarização com histerese**.

#### Limiarização com Histerese
Usa dois limiares: um **limite alto ($T_H$)** e um **limite baixo ($T_L$)**, para classificar os pixels:
* **Bordas fortes:** Intensidade $> T_H$.
* **Não-bordas:** Intensidade $< T_L$ (descartados).
* **Bordas fracas:** Intensidade entre $T_L$ e $T_H$ (mantidas apenas se conectadas a bordas fortes).

**Procedimento:**
1. Seleciona um pixel de borda forte.
2. Verifica os pixels adjacentes.
3. Se um pixel adjacente for uma borda fraca, converte-o em borda forte.
4. Repete o processo até que não haja mais pixels conectados a serem processados.

---

### Transformada de Hough

Técnica utilizada para detectar formas geométricas (como linhas e círculos) em imagens binárias.

* **Espaço de parâmetros cartesiano:** Todos os pontos na reta $b = -x_i a + y_i$ representam todas as possíveis retas que passam pelo ponto $(x_i, y_i)$.
* **Parametrização normal (polar):** Evita problemas com retas verticais (inclinação infinita):

$$x\cos(\theta) + y\sin(\theta) = \rho$$

* **Intervalos dos parâmetros:** Tomando o centro da imagem como origem $(0,0)$:
  * $\theta \in [-90^\circ, +90^\circ]$
  * $\rho \in [-D, +D]$, onde $D$ é a distância máxima entre os cantos opostos (diagonal da imagem).
  * Para uma imagem quadrada de lado $L$, a diagonal é:

$$D = \sqrt{L^2 + L^2} = L\sqrt{2}$$


As intersecções são aquelas retas que passam pelos mesmos pontos.

A Transformada de hough encontra os coeficientes $(\rho, \theta)$ de todas as retas que passam por cada ponto da imagem binária. A cada intersecção, incrementa-se o valor do acumulador correspondente a $(\rho, \theta)$. Ao final, os picos no acumulador indicam as retas mais prováveis na imagem.

Portanto, se tenho 3 ocorrencias de intersecção, significa que 3 pontos da imagem estão alinhados e, portanto, formam uma reta. 

