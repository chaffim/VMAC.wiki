![VMAC — Visão de Máquina e Aprendizagem Computacional](https://github.com/chaffim/VMAC/blob/main/logos/logo_VMAC_Prof_Marcus_Chaffim_web_256cores.png?raw=true)

# VMAC

**Visão de Máquina e Aprendizagem Computacional**
<br />

*Disciplina Optativa de Graduação em Engenharia Eletrônica da Universidade de Brasília - UnB*

---

> **Prof. Marcus Chaffim** - UnB | FCTE | [Engenharia Eletrônica](https://eletronica.unb.br/) | [SIGAA](https://sigaa.unb.br/sigaa/public/docente/portal.jsf?siape=1901903) | [Docentes](https://eletronica.unb.br/corpo-docente/)
>
>> LinkedIn -- [Marcus Chaffim](https://www.linkedin.com/in/chaffim/?locale=en-US)  
>> Google Acadêmico -- [Prof. Marcus Chaffim](https://scholar.google.com.br/citations?user=Dp-Z0gcAAAAJ&hl=pt-BR)  
>> ORCID -- <https://orcid.org/0000-0001-5876-9910>  
>> Linktree -- [Marcus Chaffim (demais links)](https://linktr.ee/chaffim)

---

## **FGA0261 – TÓPICOS ESPECIAIS EM ELETRÔNICA**

**Tema:** VISÃO DE MÁQUINA E APRENDIZAGEM COMPUTACIONAL (VMAC)

[SIGAA - Disciplinas do Docente](https://sigaa.unb.br/sigaa/public/docente/disciplinas.jsf?siape=1901903) | [Disciplinas optativas da Engenharia Eletrônica](https://eletronica.unb.br/disciplinas-optativas-da-eletronica/)

**PLANO DE ENSINO** (CURSO MINISTRADO EM MODALIDADE PRESENCIAL)

> <https://github.com/chaffim/VMAC/blob/main/docs/Plano_de_Ensino_-_Topicos_Esp_Elet_-_VMAC_2026-02_-_Prof_Marcus_Chaffim.pdf>

**Semestre:** 2026/02

**Turma 04 (46M34):** quartas e sextas-feiras, das 10h00 às 11h50, sala I7, Campus UnB Gama.

**Créditos:** 4 integralizáveis. **Carga horária:** 60 horas. **Dedicação semanal prevista:** 8 horas (4 horas de aulas teórico-práticas presenciais e 4 horas de estudo dirigido).

**Atendimento:** sextas-feiras, das 12h às 13h, sala 11, ou pelo [Aprender 3](https://aprender3.unb.br/) e por [e-mail](mailto:chaffim@unb.br).

### CONHECIMENTOS PRÉVIOS RECOMENDADOS

- Álgebra Linear
- Probabilidade e Estatística Aplicada à Engenharia
- Programação Básica em Python

[Repositório VMAC](https://github.com/chaffim/VMAC) | [Programa](#programa) | [Bibliografia](#bibliografia) | [Avaliação](#avaliacao) | [Projeto final](#projeto) | [Leituras das 32 aulas](#leituras)

---

## DADOS DA OFERTA DE 2026.02

### Ementa – VMAC (FGA0261)

<ol type="1">
  <li>Formação, amostragem e representação de imagens digitais.</li>
  <li>Óptica, sensores, cor e radiometria.</li>
  <li>Filtragem espacial, análise de Fourier e representações multirresolução.</li>
  <li>Segmentação clássica e morfologia matemática.</li>
  <li>Geometria de câmeras, calibração e metrologia por imagem.</li>
  <li>Geometria de múltiplas vistas e reconstrução tridimensional.</li>
  <li>Extração de características e aprendizagem de máquina clássica.</li>
  <li>Redes neurais profundas, transferência de aprendizagem e inferência embarcada.</li>
  <li>Detecção de objetos, segmentação profunda e estimação de pose.</li>
  <li>Atenção, Transformers e aprendizagem autossupervisionada.</li>
  <li>Modelos generativos, reconstrução neural e modelos multimodais e fundacionais.</li>
  <li>Explicabilidade, reprodutibilidade, ética e avaliação de sistemas de visão.</li>
</ol>

---

<a name="programa"></a>

### Programa – VMAC (FGA0261)

<ol type="i">
  <li><strong>Aulas 01–02.</strong> Visão de máquina e visão computacional. Amostragem, quantização, histogramas, estatísticas e representação matricial de imagens.</li>
  <li><strong>Aulas 03–04.</strong> Câmera de orifício, lentes, sensores CCD e CMOS, mosaico Bayer, exposição, calibração radiométrica, imagens de alta faixa dinâmica e espaços de cor.</li>
  <li><strong>Aulas 05–07.</strong> Convolução, suavização e detecção de bordas. Transformada de Fourier, filtragem espectral e aliasing. Pirâmides gaussianas e laplacianas, bancos de filtros, wavelets discretas e complexas de árvore dupla.</li>
  <li><strong>Aula 08.</strong> Limiarização de Otsu, crescimento de regiões, erosão, dilatação e segmentação por linhas divisórias de águas (<em>watershed</em>).</li>
  <li><strong>Aulas 09–10.</strong> Coordenadas homogêneas, matrizes de projeção, homografias e calibração pelo método de Zhang. Medição dimensional e propagação de incertezas.</li>
  <li><strong>Aulas 11–12.</strong> Geometria epipolar, matrizes fundamental e essencial, estimação robusta, disparidade e triangulação. Estrutura a partir do movimento, ajuste de feixe e registro de nuvens de pontos.</li>
  <li><strong>Aulas 13–14.</strong> Pontos de interesse, descritores SIFT, ORB e HOG, correspondência e vocabulários visuais. Classificação por vizinhos mais próximos, máquinas de vetores de suporte e florestas aleatórias. Validação cruzada e métricas.</li>
  <li><strong>Aulas 15–20.</strong> Perceptrons multicamadas, retropropagação, otimização e regularização. Redes convolucionais, conexões residuais, ajuste fino, poda, quantização e destilação de conhecimento.</li>
  <li><strong>Aulas 21–25.</strong> Caixas delimitadoras, sobreposição e precisão média. Detectores R-CNN, SSD e YOLO. Segmentação semântica, de instâncias e panóptica. Estimação de pose por pontos-chave e mapas de calor.</li>
  <li><strong>Aulas 26–27.</strong> Autoatenção, atenção multicabeça, Vision Transformer e Swin Transformer. Aprendizagem contrastiva e autossupervisionada com SimCLR, MoCo, BYOL e DINO.</li>
  <li><strong>Aulas 28–30.</strong> Autoencodificadores variacionais, redes adversárias generativas e difusão. Campos de radiância neural e representação por gaussianas tridimensionais. Alinhamento entre imagens e linguagem com CLIP e segmentação orientada por indicações com Segment Anything.</li>
  <li><strong>Aulas 31–32.</strong> Saliência, oclusão e Grad-CAM. Calibração de confiança, robustez, vieses, equidade, privacidade e documentação de modelos e dados. Demonstração, arguição e avaliação da reprodutibilidade dos projetos finais.</li>
</ol>

---

<a name="bibliografia"></a>

### Referências Bibliográficas – VMAC (FGA0261)

### Bibliografia Básica

#### Livro-texto principal sugerido

- **A. Torralba, P. Isola e W. T. Freeman**, *Foundations of Computer Vision*. MIT Press, 2024.  
  ISBN: 9780262048972. [Site do livro](https://visionbook.mit.edu/)

#### Demais referências básicas

- **R. Szeliski**, *Computer Vision: Algorithms and Applications*. 2ª ed. Springer, 2022.  
  ISBN: 9783030343729. [Site do livro](https://szeliski.org/Book/)

- **D. A. Forsyth e J. Ponce**, *Computer Vision: A Modern Approach*. 2ª ed. Pearson, 2012.  
  ISBN: 9780136085928.

- **R. Hartley e A. Zisserman**, *Multiple View Geometry in Computer Vision*. 2ª ed. Cambridge University Press, 2004.  
  ISBN: 9780521540513. [Site do livro](https://www.robots.ox.ac.uk/~vgg/hzbook/)

- **S. J. D. Prince**, *Understanding Deep Learning*. MIT Press, 2023.  
  ISBN: 9780262048644. [Site do livro](https://udlbook.github.io/udlbook/)

- **C. M. Bishop e H. Bishop**, *Deep Learning: Foundations and Concepts*. Springer, 2024.  
  ISBN: 9783031454677. [Site do livro](https://www.bishopbook.com/)

- **A. Zhang, Z. C. Lipton, M. Li e A. J. Smola**, *Dive into Deep Learning*. Cambridge University Press, 2023.  · .  
  ISBN: 9781009389433. [Português](https://pt.d2l.ai/) [Inglês](https://d2l.ai/)

---

### Bibliografia Complementar

- **E. R. Davies**, *Computer Vision: Principles, Algorithms, Applications, Learning*. 5ª ed. Academic Press, 2017.  
  ISBN: 9780128092842.

- **S. J. D. Prince**, *Computer Vision: Models, Learning, and Inference*. Cambridge University Press, 2012.  
  ISBN: 9781107011793. [Site do livro](https://udlbook.github.io/cvbook/)

- **I. Goodfellow, Y. Bengio e A. Courville**, *Deep Learning*. MIT Press, 2016.  
  ISBN: 9780262035613. [Site do livro](https://www.deeplearningbook.org/)

- **C. M. Bishop**, *Pattern Recognition and Machine Learning*. Springer, 2006.  
  ISBN: 9780387310732. [PDF](https://www.microsoft.com/en-us/research/wp-content/uploads/2006/01/Bishop-Pattern-Recognition-and-Machine-Learning-2006.pdf)

- **K. P. Murphy**, *Probabilistic Machine Learning: An Introduction*. MIT Press, 2022.  
  ISBN: 9780262046824. [Site do livro](https://probml.github.io/pml-book/book1.html)

- **K. P. Murphy**, *Probabilistic Machine Learning: Advanced Topics*. MIT Press, 2023.  
  ISBN: 9780262048439. [Site do livro](https://probml.github.io/pml-book/book2.html)

- **D. Barber**, *Bayesian Reasoning and Machine Learning*. Cambridge University Press, 2012.  
  ISBN: 9780521518147. [Site do livro](http://web4.cs.ucl.ac.uk/staff/D.Barber/pmwiki/pmwiki.php?n=Brml.HomePage)

- **D. Jurafsky e J. H. Martin**, *Speech and Language Processing*. 3ª ed., versão em elaboração.  
  [Site do livro](https://web.stanford.edu/~jurafsky/slp3/)

- **B. K. P. Horn**, *Robot Vision*. MIT Press, 1986. .  
  ISBN: 9780262537377. [Notas de aula do MIT](https://ocw.mit.edu/courses/6-801-machine-vision-fall-2020/resources/mit6_801f20_lecturenotes/)

- **S. Theodoridis**, *Machine Learning: From the Classics to Deep Networks, Transformers, and Diffusion Models*. 3ª ed. Academic Press, 2025.  
  ISBN: 9780443292385.

---

### Recursos de implementação e pesquisa

[OpenCV](https://docs.opencv.org/) · [PyTorch](https://pytorch.org/docs/stable/) · [Google Colab](https://colab.research.google.com/) · [CVF Open Access](https://openaccess.thecvf.com/) · [arXiv — Visão Computacional](https://arxiv.org/list/cs.CV/recent) · [IA Wiki](https://ia.wiki.br/)


· [Preliminares do D2L](https://pt.d2l.ai/chapter_preliminaries/index.html)


· [Notebook legado PDI para VMAC - Análise de Imagens](https://github.com/chaffim/VMAC/blob/main/notebooks/vmac_ex01_analise_imag_v01.ipynb)

---

### Questões de engenharia por bloco

Como estimar a distância até um objeto a partir de imagens? Com duas câmeras calibradas, podemos triangular pontos correspondentes. Com uma única câmera, podemos usar uma rede treinada para estimar profundidade. Para comparar os resultados, precisamos saber em que escala cada método opera, como obter medidas de referência e em quais cenas as estimativas falham.

Em VMAC, esse tipo de problema orienta o estudo da formação de imagens, da geometria de múltiplas vistas e da aprendizagem computacional. Os estudantes implementam métodos clássicos e redes profundas, medem o desempenho e justificam escolhas de projeto com base nos resultados.

| Aulas | Conteúdo | Questão de engenharia |
|---|---|---|
| [01–04](#bloco-1) | Amostragem, quantização, histogramas, óptica, sensores, cor e radiometria | Como distinguir variações de iluminação de mudanças no objeto? |
| [05–08](#bloco-1) | Convolução, bordas, Fourier, wavelets, pirâmides, segmentação e morfologia | Como reduzir o ruído sem perder detalhes relevantes para a medição? |
| [09–12](#bloco-2) | Homografias, calibração, incerteza, geometria epipolar, estéreo e reconstrução 3D | Como um erro de localização em pixels afeta a distância calculada? |
| [13–14](#bloco-2) | Descritores locais, correspondência robusta, classificadores e validação cruzada | Como testar a generalização para cenas inéditas? |
| [15–20](#bloco-3) | Retropropagação, otimização, redes convolucionais, transferência de aprendizagem e inferência em dispositivos embarcados | Qual modelo atende simultaneamente aos limites de memória, latência e erro? |
| [21–26](#bloco-3) | Detecção, segmentação semântica, de instâncias e panóptica, pose, atenção e Transformers | Como escolher entre caixas, máscaras e pontos-chave para representar a saída? |
| [27–30](#bloco-4) | Aprendizagem autossupervisionada, geração de imagens, campos neurais e modelos multimodais | Como avaliar um modelo quando há poucos exemplos rotulados? |
| [31–32](#bloco-4) | Explicabilidade, reprodutibilidade, vieses, transparência e defesa dos projetos | Em quais condições os resultados sustentam o uso do sistema? |

<a name="avaliacao"></a>

### Avaliação – VMAC (FGA0261)

| Atividade | Entrega prevista no plano de ensino | Pontos |
|---|---|---:|
| Sete listas individuais | Exercícios teóricos e implementação em Python, 4 pontos por lista | 28 |
| Miniprojeto 1 | Aula 12 · Calibração de câmera e visão estéreo ou estrutura a partir do movimento. Código e relatório de 6 a 10 páginas | 15 |
| Miniprojeto 2 | Aula 23 · Classificação e detecção com redes profundas. Código PyTorch e relatório de 8 a 12 páginas | 15 |
| Projeto final | Aulas 14, 23 e 32 · Duas entregas parciais e defesa | 42 |
| **Total** | | **100** |

**Aprovação.** A aprovação na disciplina exige pelo menos 50 pontos no total, frequência mínima de 75%, e, simultaneamente, 15 pontos nas listas, 16 pontos na soma dos dois miniprojetos e 25 pontos no projeto final.

Os miniprojetos e o projeto final podem ser individuais ou em dupla. As datas e as instruções de cada entrega serão divulgadas por meio da página da disciplina no moodle da UnB: **Aprender3** - <https://aprender3.unb.br/>.

<a name="projeto"></a>

### Projeto final

Combine um método clássico ou geométrico com uma técnica de aprendizagem profunda. Utilize dados reais, obtidos por captura própria ou em conjunto público, e apresente uma implementação funcional com avaliação quantitativa.

| Etapa | Evidência solicitada | Pontos |
|---|---|---:|
| Aula 14 · Primeiro ponto de controle | Proposta detalhada de 3 a 5 páginas | 5 |
| Aula 23 · Segundo ponto de controle | Progresso e resultados preliminares | 5 |
| Aula 32 · Implementação | Repositório GitHub com código-fonte comentado e funcional | 10 |
| Aula 32 · Relatório | PDF de 12 a 20 páginas no formato IEEE ICCV, com métricas, discussão e conclusões | 10 |
| Aula 32 · Defesa | Apresentação, demonstração e arguição técnica, com slides em PDF ou PPTX | 12 |
| **Total** | **10 pontos de acompanhamento e 32 de entrega final** | **42** |

#### Temas propostos no Aprender 3

| Proposta | Métodos em comparação | Pergunta para orientar o experimento |
|---|---|---|
| 04 · Profundidade | Estimativa monocular neural e estéreo geométrico | Como alinhar as escalas sem usar o conjunto de teste para ajustar o modelo? |
| 05 · Explicabilidade | Grad-CAM em redes convolucionais e mapas de atenção em Vision Transformers | O que ocorre com a predição quando se ocultam as regiões destacadas? |
| 06 · Homografia | SIFT ou ORB e SuperPoint | Como variam o erro de reprojeção e a taxa de correspondências válidas com a mudança de perspectiva? |
| 07 · Anomalias em vídeo | Autoencodificador convolucional e subtração de fundo | Quantos falsos alarmes surgem por hora após uma mudança de iluminação? |
| 08 · Busca por similaridade | Hash perceptual e representações vetoriais profundas | O objetivo é encontrar cópias modificadas ou imagens de conteúdo semelhante? |
| 09 · Rastreamento | Fluxo óptico e DeepSORT | Como separar falhas de detecção de trocas de identidade após oclusões? |

**Preparação para a defesa.** Identifique a origem dos dados, descreva as partições de treino, validação e teste e justifique as métricas. Apresente pelo menos um caso de falha para discussão. Registre as versões das bibliotecas e os comandos necessários para reproduzir os resultados. Observe as orientações do plano sobre autoria, uso de inteligência artificial e proteção de dados.

---

<a name="leituras"></a>

## Leituras por aula

Selecione o título da aula para consultar os capítulos, os materiais de apoio e a pergunta de estudo. A numeração do *Dive into Deep Learning* (D2L) pode variar entre edições. Use o título da seção como referência.

 · [01–08 · Imagens](#bloco-1)
 · [09–14 · Geometria e aprendizagem clássica](#bloco-2)
 · [15–26 · Redes profundas](#bloco-3)
 · [27–32 · Modelos contemporâneos e projetos](#bloco-4)

<a name="bloco-1"></a>

### Bloco 1 · Formação, representação e análise de imagens

<details>
<summary><strong>Aula 1 — Introdução à Visão de Máquina e Aprendizagem Computacional</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 1, Cap. 2, Cap. 4.
  - Cap. 1 (The Challenge of Vision): <https://visionbook.mit.edu/taxonomy.html>
  - Cap. 2 (A Simple Vision System): <https://visionbook.mit.edu/simplesystem.html>
  - Cap. 4 (Computer Vision and Society): <https://visionbook.mit.edu/fairness.html>
- **Szeliski (2022)** — Cap. 1 (Preliminaries). Panorama histórico, aplicações e arquitetura geral.
- **Prince (2012)** — Cap. 1 (Preliminaries). Filosofia de modelagem probabilística.
  - **Material complementar (Further reading)** — Livro completo Computer vision: models, learning, and inference (2012): <http://computervisionmodels.com/>
- **D2L** — Cap. 1 (Preliminaries). Motivação e pedagogia “aprender fazendo”.
  - **1 Preliminares** · Português  
    <https://pt.d2l.ai/chapter_preliminaries/index.html>  
    Inglês · <https://d2l.ai/chapter_preliminaries/>

**IA Wiki · Leituras complementares**

> Que tarefas exigem localizar objetos e quais exigem apenas classificar a imagem?

- **Visão computacional** - <https://ia.wiki.br/visao-computacional>
- **Machine learning** - <https://ia.wiki.br/machine-learning>
- **Deep learning** - <https://ia.wiki.br/deep-learning>
- **Classificação de imagens** - <https://ia.wiki.br/visao-computacional/classificacao-de-imagens>
- **Detecção de objetos** - <https://ia.wiki.br/visao-computacional/deteccao-de-objetos>
- **Segmentação de imagens** - <https://ia.wiki.br/visao-computacional/segmentacao-de-imagens>

</details>

<details>
<summary><strong>Aula 2 — Modelo de Imagem Digital: Amostragem, Quantização e Histogramas</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 5, Cap. 20, Cap. 21.
  - Cap. 5 (Imaging): <https://visionbook.mit.edu/imaging.html>
  - Cap. 20 (Image Sampling and Aliasing): <https://visionbook.mit.edu/sampling_and_aliasing.html>
  - Cap. 21 (Downsampling and Upsampling Images): <https://visionbook.mit.edu/upsamplig_downsampling_2.html>
- **Szeliski (2022)** — Cap. 2 (Image Formation) e Cap. 3 (Image Processing). Amostragem/quantização e histogramas com detalhamento matemático.
- **Prince (2012)** — Cap. 13 (Image Preprocessing and Feature Extraction). Representação, amostragem, quantização e histogramas.
  - **Material complementar (Further reading)** — Image Processing (Prince, material complementar): <https://drive.google.com/file/d/1r3V1GC5grhPF2pD91izuE0hTrTUEpQ9I/view> — cobre whitening, equalização de histograma, filtragem, bordas e cantos.

**IA Wiki · Leituras complementares**

> Como representar uma imagem em uma matriz e interpretar a distribuição dos níveis de cinza?

- **Processamento de imagens** - <https://ia.wiki.br/visao-computacional/fundamentos-de-imagens>
- **Álgebra linear** - <https://ia.wiki.br/matematica/algebra-linear>
- **Tensor** - <https://ia.wiki.br/matematica/tensor>
- **Probabilidade e estatística** - <https://ia.wiki.br/matematica/probabilidade-e-estatistica>
- **Teoria da informação** - <https://ia.wiki.br/matematica/teoria-da-informacao>
- **Normalização e padronização** - <https://ia.wiki.br/machine-learning/normalizacao-e-padronizacao>

</details>

<details>
<summary><strong>Aula 3 — Formação de Imagem: Luz, Lentes, Modelo Pinhole e Sensores</strong></summary>

- **Szeliski (2022)** — Cap. 2 (Image Formation). Cobertura enciclopédica: pinhole, lentes, distância focal, campo de visão, abertura, profundidade de campo, sensores CCD/CMOS, Bayer e pipeline RAW.
- **Torralba, Isola & Freeman (2024)** — Cap. 5 e Cap. 6.
  - Cap. 5 (Imaging): <https://visionbook.mit.edu/imaging.html>
  - Cap. 6 (Lenses): <https://visionbook.mit.edu/lenses.html>
- **Prince (2012)** — Cap. 14 (The Pinhole Camera). Formalização matemática do modelo pinhole e da projeção perspectiva.
  - **Material complementar (Further reading)** — Pinhole camera (Prince, material complementar): <https://drive.google.com/file/d/1dbMBE13MWcd84dEGjYeWsC6eXouoC0xn/view> — cobre modelo pinhole, distorção radial, coordenadas homogêneas e aprendizado de parâmetros extrínsecos/intrínsecos.

**IA Wiki · Leituras complementares**

> Como a projeção da cena e a amostragem no sensor determinam a posição de um ponto na imagem?

- **Visão 3D** - <https://ia.wiki.br/visao-computacional/visao-3d>
- **Processamento de imagens** - <https://ia.wiki.br/visao-computacional/fundamentos-de-imagens>
- **Visão computacional** - <https://ia.wiki.br/visao-computacional>
- **Álgebra linear** - <https://ia.wiki.br/matematica/algebra-linear>
- **Probabilidade e estatística** - <https://ia.wiki.br/matematica/probabilidade-e-estatistica>

</details>

<details>
<summary><strong>Aula 4 — Cor e Radiometria da Câmera</strong></summary>

- **Szeliski (2022)** — Cap. 2 (Image Formation). Radiometria, resposta do sensor, faixa dinâmica, espaços de cor, balanço de branco, gama e constância de cor.
- **Torralba, Isola & Freeman (2024)** — Cap. 5 e Cap. 8.
  - Cap. 5 (Imaging): <https://visionbook.mit.edu/imaging.html>
  - Cap. 8 (Color): <https://visionbook.mit.edu/color.html>
- **Prince (2012)** — Cap. 13 (Image Preprocessing). Espaços de cor e operações radiométricas no pré-processamento.

**IA Wiki · Leituras complementares**

> O que muda na interpretação dos valores de um pixel ao trocar o espaço de cor?

- **Processamento de imagens** - <https://ia.wiki.br/visao-computacional/fundamentos-de-imagens>
- **Tensor** - <https://ia.wiki.br/matematica/tensor>
- **Álgebra linear** - <https://ia.wiki.br/matematica/algebra-linear>
- **Aumento de dados** - <https://ia.wiki.br/dados/aumento-de-dados>
- **Normalização e padronização** - <https://ia.wiki.br/machine-learning/normalizacao-e-padronizacao>

</details>

<details>
<summary><strong>Aula 5 — Convolução e Filtragem Espacial</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 17 e Cap. 18.
  - Cap. 17 (Blur Filters): <https://visionbook.mit.edu/blurring_2.html>
  - Cap. 18 (Image Derivatives): <https://visionbook.mit.edu/derivatives.html>
- **Szeliski (2022)** — Cap. 3 (Image Processing). Filtros medianos e bilaterais, kernels e sistemas lineares invariantes ao deslocamento.
- **Prince (2012)** — Cap. 13 (Image Preprocessing). Filtragem espacial como pré-processamento.
  - **Material complementar (Further reading)** — Image Processing (Prince, material complementar): <https://drive.google.com/file/d/1r3V1GC5grhPF2pD91izuE0hTrTUEpQ9I/view> — filtragem, bordas e cantos.
- **Prince (2023)** — Cap. 10 (Convolutional Networks). Passagem dos filtros projetados aos filtros aprendidos.
  - Cap. 10 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap10/10_1_1D_Convolution.ipynb>
- **D2L** — Cap. 6 (Convolutional Neural Networks). Implementação de convolução com padding, stride e canais.
  - **6 Redes Neurais Convolucionais** · Português  
    <https://pt.d2l.ai/chapter_convolutional-neural-networks/index.html>  
    Inglês · <https://d2l.ai/chapter_convolutional-neural-networks/>

**IA Wiki · Leituras complementares**

> Como os coeficientes de um filtro determinam sua resposta a uma borda?

- **Processamento de imagens** - <https://ia.wiki.br/visao-computacional/fundamentos-de-imagens>
- **Redes neurais convolucionais (CNN)** - <https://ia.wiki.br/deep-learning/redes-neurais-convolucionais>
- **Álgebra linear** - <https://ia.wiki.br/matematica/algebra-linear>
- **Tensor** - <https://ia.wiki.br/matematica/tensor>
- **Cálculo para IA** - <https://ia.wiki.br/matematica/calculo-para-ia>
- **Visão computacional** - <https://ia.wiki.br/visao-computacional>

</details>

<details>
<summary><strong>Aula 6 — Análise de Fourier em Imagens</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 16 e Cap. 20.
  - Cap. 16 (Fourier Analysis): <https://visionbook.mit.edu/image_processing_fourier.html>
  - Cap. 20 (Image Sampling and Aliasing): <https://visionbook.mit.edu/sampling_and_aliasing.html>
- **Szeliski (2022)** — Cap. 3 (Image Processing). Cobertura matemática superior: filtragem passa-baixas/passa-altas, amostragem 2D, reconstrução e janelamento.
- **Prince (2012)** — Cap. 13 (Image Preprocessing). Introdução compacta e útil como primeiro contato.

**IA Wiki · Leituras complementares**

> Relacione a convolução espacial à multiplicação no domínio da frequência. Que componentes a suavização atenua?

- **Processamento de imagens** - <https://ia.wiki.br/visao-computacional/fundamentos-de-imagens>
- **Álgebra linear** - <https://ia.wiki.br/matematica/algebra-linear>
- **Redes neurais convolucionais (CNN)** - <https://ia.wiki.br/deep-learning/redes-neurais-convolucionais>
- **Teoria da informação** - <https://ia.wiki.br/matematica/teoria-da-informacao>

</details>

<details>
<summary><strong>Aula 7 — Wavelets e Representações Multirresolução</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 22 e Cap. 23.
  - Cap. 22 (Filter Banks): <https://visionbook.mit.edu/spatial_filter_sets.html>
  - Cap. 23 (Image Pyramids): <https://visionbook.mit.edu/pyramids_new_notation.html>
- **Szeliski (2022)** — Cap. 3 (Image Processing). Transformadas wavelet (QMF, steerable pyramids) e aplicações.

**IA Wiki · Leituras complementares**

> Compare a redução de resolução nas redes convolucionais com a subamostragem em bancos de filtros. Que informação se perde?

- **Processamento de imagens** - <https://ia.wiki.br/visao-computacional/fundamentos-de-imagens>
- **Redes neurais convolucionais (CNN)** - <https://ia.wiki.br/deep-learning/redes-neurais-convolucionais>
- **Álgebra linear** - <https://ia.wiki.br/matematica/algebra-linear>
- **Teoria da informação** - <https://ia.wiki.br/matematica/teoria-da-informacao>
- **Engenharia de Atributos** - <https://ia.wiki.br/machine-learning/engenharia-de-atributos>

</details>

<details>
<summary><strong>Aula 8 — Segmentação Clássica e Morfologia Matemática Mínima</strong></summary>

- **Szeliski (2022)** — Cap. 3 (Image Processing) e Cap. 7 (Feature Detection and Matching). Otsu, morfologia, transformada de distância, Watershed e crescimento de regiões.
- **Torralba, Isola & Freeman (2024)** — Cap. 31 e Cap. 27.
  - Cap. 31 (Perceptual Grouping): <https://visionbook.mit.edu/perceptual_organization.html>
  - Cap. 27 (Statistical Image Models): <https://visionbook.mit.edu/stat_image_models_revised.html>
- **Prince (2012)** — Cap. 11 (Models for Grids) e Cap. 13 (Image Preprocessing). MRFs para segmentação e limiarização/morfologia.
  - **Material complementar (Further reading)** — Image Processing (Prince, material complementar): <https://drive.google.com/file/d/1r3V1GC5grhPF2pD91izuE0hTrTUEpQ9I/view> — inclui filtragem, bordas e cantos, relevantes para segmentação clássica.

**IA Wiki · Leituras complementares**

> Como avaliar uma máscara obtida por limiarização ou agrupamento de pixels?

- **Segmentação de imagens** - <https://ia.wiki.br/visao-computacional/segmentacao-de-imagens>
- **Processamento de imagens** - <https://ia.wiki.br/visao-computacional/fundamentos-de-imagens>
- **K-means** - <https://ia.wiki.br/machine-learning/k-means>
- **Métricas de visão computacional** - <https://ia.wiki.br/visao-computacional/avaliacao-para-visao>
- **Clusterização** - <https://ia.wiki.br/machine-learning/clusterizacao>
- **Precisão e revocação** - <https://ia.wiki.br/machine-learning/precisao-e-revocacao>

</details>

[Voltar às leituras](#leituras) · [Início](#vmac)

<a name="bloco-2"></a>

### Bloco 2 · Geometria, metrologia e aprendizagem clássica

<details>
<summary><strong>Aula 9 — Geometria de Câmera e Transformações Projetivas</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 38 e Cap. 39.
  - Cap. 38 (Representing Images and Geometry): <https://visionbook.mit.edu/homogeneous_coordinates.html>
  - Cap. 39 (Camera Modeling and Calibration): <https://visionbook.mit.edu/imaging_geometry.html>
- **Szeliski (2022)** — Cap. 2 (Image Formation) e Cap. 8 (Image Alignment and Stitching). Modelo matricial, homografias, DLT, normalização e retificação.
- **Prince (2012)** — Cap. 14 (The Pinhole Camera) e Cap. 15 (Models for Transformations). Formalização matemática das transformações geométricas e DLT.
  - **Material complementar (Further reading)** — Geometric transformations (Prince, material complementar): <https://drive.google.com/file/d/1UArrb1ovqvZHbv90MufkW372r__ZZACQ/view> — transformações euclidianas, similaridade, afins e projetivas; ajuste de modelos de transformação.
  - **Material complementar (Further reading)** — Linear algebra (Prince, material complementar): <https://drive.google.com/file/d/1j2v2n6STPnblOCZ1_GBcVAZrsYkjPYwR/view> — vetores, matrizes, transformações lineares, SVD, problemas de mínimos quadrados.

**IA Wiki · Leituras complementares**

> Em que condições uma homografia descreve a transformação entre duas imagens?

- **Visão 3D** - <https://ia.wiki.br/visao-computacional/visao-3d>
- **Processamento de imagens** - <https://ia.wiki.br/visao-computacional/fundamentos-de-imagens>
- **Álgebra linear** - <https://ia.wiki.br/matematica/algebra-linear>
- **Decomposição em valores singulares (SVD)** - <https://ia.wiki.br/matematica/decomposicao-em-valores-singulares>
- **Aumento de dados** - <https://ia.wiki.br/dados/aumento-de-dados>
- **Otimização matemática** - <https://ia.wiki.br/matematica/otimizacao-matematica>

</details>

<details>
<summary><strong>Aula 10 — Calibração de Câmeras e Rudimentos de Metrologia por Imagem</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 39 e Cap. 42.
  - Cap. 39 (Camera Modeling and Calibration): <https://visionbook.mit.edu/imaging_geometry.html>
  - Cap. 42 (Single View Metrology): <https://visionbook.mit.edu/3d_scene_understanding_single_view.html>
- **Szeliski (2022)** — Cap. 2 (Image Formation) e Cap. 11 (Structure from Motion and SLAM). Calibração e extensão para metrologia no contexto de SfM.
- **Prince (2012)** — Cap. 14 (The Pinhole Camera) e Cap. 16 (Multiple Cameras). Derivação da calibração intrínseca/extrínseca e extensão para múltiplas câmeras.
  - **Material complementar (Further reading)** — Pinhole camera (Prince, material complementar): <https://drive.google.com/file/d/1dbMBE13MWcd84dEGjYeWsC6eXouoC0xn/view> — aprendizado de parâmetros extrínsecos e intrínsecos, inferência de pontos 3D.

**IA Wiki · Leituras complementares**

> Como distinguir os parâmetros internos da câmera de sua posição e orientação? Como verificar o erro de reprojeção?

- **Visão 3D** - <https://ia.wiki.br/visao-computacional/visao-3d>
- **Álgebra linear** - <https://ia.wiki.br/matematica/algebra-linear>
- **Decomposição em valores singulares (SVD)** - <https://ia.wiki.br/matematica/decomposicao-em-valores-singulares>
- **Otimização matemática** - <https://ia.wiki.br/matematica/otimizacao-matematica>
- **Métricas de regressão** - <https://ia.wiki.br/machine-learning/metricas-de-regressao>
- **Quantificação de incerteza** - <https://ia.wiki.br/machine-learning/quantificacao-de-incerteza>

</details>

<details>
<summary><strong>Aula 11 — Geometria de Duas Vistas</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 40 e Cap. 41.
  - Cap. 40 (Stereo Vision): <https://visionbook.mit.edu/3d_scene_understanding_stereo.html>
  - Cap. 41 (Homographies): <https://visionbook.mit.edu/homography.html>
- **Szeliski (2022)** — Cap. 7 (Feature Detection and Matching), Cap. 8 (Image Alignment) e Cap. 11 (SfM and SLAM). Distribuição do tema entre correspondência, alinhamento e geometria multivista.
- **Prince (2012)** — Cap. 16 (Multiple Cameras). Geometria epipolar, matrizes Fundamental/Essencial, oito pontos e retificação com rigor probabilístico.
  - **Material complementar (Further reading)** — Multiple cameras (Prince, material complementar): <https://drive.google.com/file/d/1RqUoc7kvK8vqZF1NVuw7bIex9v4_QlSx/view> — geometria de duas vistas, matriz essencial, matriz fundamental, pipeline de reconstrução, retificação e reconstrução multivista.

**IA Wiki · Leituras complementares**

> Como a geometria epipolar restringe a busca por pontos correspondentes?

- **Visão 3D** - <https://ia.wiki.br/visao-computacional/visao-3d>
- **Decomposição em valores singulares (SVD)** - <https://ia.wiki.br/matematica/decomposicao-em-valores-singulares>
- **Álgebra linear** - <https://ia.wiki.br/matematica/algebra-linear>
- **Fluxo óptico** - <https://ia.wiki.br/visao-computacional/fluxo-optico>
- **Processamento de imagens** - <https://ia.wiki.br/visao-computacional/fundamentos-de-imagens>
- **Otimização matemática** - <https://ia.wiki.br/matematica/otimizacao-matematica>

</details>

<details>
<summary><strong>Aula 12 — Reconstrução Tridimensional Clássica</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 40, Cap. 43 e Cap. 44.
  - Cap. 40 (Stereo Vision): <https://visionbook.mit.edu/3d_scene_understanding_stereo.html>
  - Cap. 43 (Learning to Estimate Depth from a Single Image): <https://visionbook.mit.edu/3d_learning.html>
  - Cap. 44 (Multiview Geometry and Structure from Motion): <https://visionbook.mit.edu/multiview.html>
- **Szeliski (2022)** — Cap. 11 (SfM and SLAM), Cap. 12 (Depth Estimation) e Cap. 13 (3D Reconstruction). SfM, Bundle Adjustment, SLAM, disparidade, triangulação, nuvens de pontos e ICP.
- **Prince (2012)** — Cap. 16 (Multiple Cameras) e Cap. 19 (Models for Shape). Base para triangulação e modelagem probabilística da forma.
  - **Material complementar (Further reading)** — Multiple cameras (Prince, material complementar): <https://drive.google.com/file/d/1RqUoc7kvK8vqZF1NVuw7bIex9v4_QlSx/view> — pipeline de reconstrução de duas vistas e reconstrução multivista.

**IA Wiki · Leituras complementares**

> Como erros de correspondência afetam a profundidade estimada por triangulação?

- **Visão 3D** - <https://ia.wiki.br/visao-computacional/visao-3d>
- **Decomposição em valores singulares (SVD)** - <https://ia.wiki.br/matematica/decomposicao-em-valores-singulares>
- **Processamento de imagens** - <https://ia.wiki.br/visao-computacional/fundamentos-de-imagens>
- **Álgebra linear** - <https://ia.wiki.br/matematica/algebra-linear>
- **Otimização matemática** - <https://ia.wiki.br/matematica/otimizacao-matematica>
- **Fluxo óptico** - <https://ia.wiki.br/visao-computacional/fluxo-optico>

</details>

<details>
<summary><strong>Aula 13 — Extração de Características Clássicas e Correspondência</strong></summary>

- **Szeliski (2022)** — Cap. 7 (Feature Detection and Matching). Cobertura integral: Harris, FAST, SIFT, SURF, ORB, HOG, invariância, razão de Lowe, filtragem cruzada e RANSAC.
- **Torralba, Isola & Freeman (2024)** — Cap. 30 e Cap. 40.
  - Cap. 30 (Representation Learning): <https://visionbook.mit.edu/representation_learning.html>
  - Cap. 40 (Stereo Vision): <https://visionbook.mit.edu/3d_scene_understanding_stereo.html>
- **Prince (2012)** — Cap. 13 (Image Preprocessing) e Cap. 18 (Models for Visual Words). Extração de características locais (HOG) e modelo de “palavras visuais”.
  - **Material complementar (Further reading)** — Image Processing (Prince, material complementar): <https://drive.google.com/file/d/1r3V1GC5grhPF2pD91izuE0hTrTUEpQ9I/view> — detecção de bordas e cantos.

**IA Wiki · Leituras complementares**

> Que medida de proximidade permite comparar descritores de pontos de interesse?

- **Processamento de imagens** - <https://ia.wiki.br/visao-computacional/fundamentos-de-imagens>
- **k-vizinhos mais próximos (k-NN)** - <https://ia.wiki.br/machine-learning/k-vizinhos-mais-proximos>
- **Similaridade de cosseno** - <https://ia.wiki.br/matematica/similaridade-de-cosseno>
- **Engenharia de Atributos** - <https://ia.wiki.br/machine-learning/engenharia-de-atributos>
- **Análise de componentes principais (PCA)** - <https://ia.wiki.br/machine-learning/analise-de-componentes-principais>
- **Normalização e padronização** - <https://ia.wiki.br/machine-learning/normalizacao-e-padronizacao>

</details>

<details>
<summary><strong>Aula 14 — Aprendizagem de Máquina Clássica para Visão</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 9, Cap. 10 e Cap. 11.
  - Cap. 9 (Introduction to Learning): <https://visionbook.mit.edu/intro_to_learning.html>
  - Cap. 10 (Gradient-Based Learning Algorithms): <https://visionbook.mit.edu/gradient_descent.html>
  - Cap. 11 (The Problem of Generalization): <https://visionbook.mit.edu/problem_of_generalization.html>
- **Szeliski (2022)** — Cap. 5 (Deep Learning) e Cap. 6 (Recognition). Fundamentos de aprendizado supervisionado e Bag of Visual Words.
- **Prince (2012)** — Cap. 6 (Learning and Inference in Vision), Cap. 8 (Regression Models) e Cap. 9 (Classification Models). Paradigma probabilístico, regressão logística e classificadores lineares.
  - **Material complementar (Further reading)** — Introduction to probability (Prince, material complementar): <https://drive.google.com/file/d/1cmxXneW122-hcfmMRjEE-n5C9T2YvuQX/view> — variáveis aleatórias, probabilidade conjunta, condicional, regra de Bayes.
  - **Material complementar (Further reading)** — Probability distributions (Prince, material complementar): <https://drive.google.com/file/d/1GI3eZNB1CjTqYHLyuRhCV215rwqANVOx/view> — distribuições Bernoulli, Beta, categórica, Dirichlet, normal univariada e multivariada.
  - **Material complementar (Further reading)** — Fitting probability distributions (Prince, material complementar): <https://drive.google.com/file/d/1DZ4rCmC7AZ8PFc51PiMUIkBO-xqKT_CG/view> — máxima verossimilhança, MAP e abordagem bayesiana.
- **D2L** — Cap. 2 (Linear Regression), Cap. 3 (Linear Classification) e Cap. 4 (Multilayer Perceptrons). Implementação de regressão linear, classificação linear e MLPs.
  - **2 Regressão Linear** · Português  
    <https://pt.d2l.ai/chapter_linear-regression/index.html>  
    Inglês · <https://d2l.ai/chapter_linear-regression/>
  - **3 Classificação Linear** · Português  
    <https://pt.d2l.ai/chapter_linear-classification/index.html>  
    Inglês · <https://d2l.ai/chapter_linear-classification/>
  - **4 Perceptrons Multicamadas** · Português  
    <https://pt.d2l.ai/chapter_multilayer-perceptrons/index.html>  
    Inglês · <https://d2l.ai/chapter_multilayer-perceptrons/>

**IA Wiki · Leituras complementares**

> Como comparar classificadores usando os mesmos descritores e as mesmas partições dos dados?

- **Máquinas de vetores de suporte (SVM)** - <https://ia.wiki.br/machine-learning/maquinas-de-vetores-de-suporte>
- **k-vizinhos mais próximos (k-NN)** - <https://ia.wiki.br/machine-learning/k-vizinhos-mais-proximos>
- **Regressão logística** - <https://ia.wiki.br/machine-learning/regressao-logistica>
- **Random forest** - <https://ia.wiki.br/machine-learning/random-forest>
- **Análise de componentes principais (PCA)** - <https://ia.wiki.br/machine-learning/analise-de-componentes-principais>
- **Validação cruzada** - <https://ia.wiki.br/machine-learning/validacao-cruzada>

</details>

[Voltar às leituras](#leituras) · [Início](#vmac)

<a name="bloco-3"></a>

### Bloco 3 · Redes profundas e percepção visual

<details>
<summary><strong>Aula 15 — Fundamentos de Redes Neurais e Retropropagação de Erro</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 12 e Cap. 14.
  - Cap. 12 (Neural Networks): <https://visionbook.mit.edu/neural_nets.html>
  - Cap. 14 (Backpropagation): <https://visionbook.mit.edu/backpropagation.html>
- **Szeliski (2022)** — Cap. 5 (Deep Learning). Mesmo território com detalhamento matemático e menções a PyTorch.
- **Prince (2023)** — Cap. 3 (Shallow Neural Networks), Cap. 4 (Deep Neural Networks) e Cap. 7 (Gradients and Initialization). Referência mais didática para retropropagação.
  - Cap. 3 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap03/3_1_Shallow_Networks_I.ipynb>
  - Cap. 4 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap04/4_1_Composing_Networks.ipynb>
  - Cap. 7 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap07/7_1_Backpropagation_in_Toy_Model.ipynb>
- **D2L** — Cap. 4 (Multilayer Perceptrons). Implementação executável de retropropagação.
  - **4 Perceptrons Multicamadas** · Português  
    <https://pt.d2l.ai/chapter_multilayer-perceptrons/index.html>  
    Inglês · <https://d2l.ai/chapter_multilayer-perceptrons/>

**IA Wiki · Leituras complementares**

> Como o gradiente da perda chega aos pesos das primeiras camadas?

- **Redes neurais artificiais** - <https://ia.wiki.br/deep-learning/redes-neurais>
- **Perceptron multicamadas (MLP)** - <https://ia.wiki.br/deep-learning/perceptron-multicamadas>
- **Funções de ativação** - <https://ia.wiki.br/deep-learning/funcoes-de-ativacao>
- **Funções de perda** - <https://ia.wiki.br/deep-learning/funcoes-de-perda>
- **Retropropagação (backpropagation)** - <https://ia.wiki.br/deep-learning/retropropagacao>
- **Cálculo para IA** - <https://ia.wiki.br/matematica/calculo-para-ia>

</details>

<details>
<summary><strong>Aula 16 — Treinamento, Regularização e Otimização de Redes Profundas</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 10, Cap. 11 e Cap. 36.
  - Cap. 10 (Gradient-Based Learning Algorithms): <https://visionbook.mit.edu/gradient_descent.html>
  - Cap. 11 (The Problem of Generalization): <https://visionbook.mit.edu/problem_of_generalization.html>
  - Cap. 36 (Training for Robustness and Generality): <https://visionbook.mit.edu/data_augmentation.html>
- **Szeliski (2022)** — Cap. 5 (Deep Learning). Inicialização, SGD, momentum, Adam, batch normalization, dropout, weight decay, aumento de dados e early stopping.
- **Prince (2023)** — Cap. 6 (Training Models), Cap. 7 (Gradients and Initialization) e Cap. 9 (Regularization). Referência mais sistemática para o ciclo de treinamento e regularização.
  - Cap. 6 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap06/6_2_Gradient_Descent.ipynb>
  - Cap. 7 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap07/7_2_Backpropagation.ipynb>
  - Cap. 9 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap09/9_1_L2_Regularization.ipynb>
  - **Material complementar (Further reading)** — Gradient-based optimization (Prince, material complementar): <https://drive.google.com/file/d/1IoOSfJ0ku89aVyM9qygPl4MVnAhMEbAZ/view> — convexidade, steepest descent, método de Newton, Gauss-Newton, line search, reparametrização.
- **D2L** — Cap. 9 (Optimization Algorithms), Cap. 4.6 (Dropout) e Cap. 2.7 (Weight Decay). Implementação de SGD, momentum, Adagrad, RMSProp, Adadelta, Adam e learning rate scheduling.
  - **9 Algoritmos de Otimização** · Português  
    <https://pt.d2l.ai/chapter_optimization/index.html>  
    Inglês · <https://d2l.ai/chapter_optimization/>
  - **4.6 Dropout** · Português  
    <https://pt.d2l.ai/chapter_multilayer-perceptrons/dropout.html>  
    Inglês · <https://d2l.ai/chapter_multilayer-perceptrons/dropout.html>
  - **2.7 Decaimento de Pesos** · Português  
    <https://pt.d2l.ai/chapter_linear-regression/weight-decay.html>  
    Inglês · <https://d2l.ai/chapter_linear-regression/weight-decay.html>

**IA Wiki · Leituras complementares**

> Quais sinais nas curvas de treino e validação sugerem sobreajuste ou taxa de aprendizado inadequada?

- **Treinamento de redes neurais** - <https://ia.wiki.br/deep-learning/treinamento-de-redes-neurais>
- **Otimizadores** - <https://ia.wiki.br/deep-learning/otimizadores>
- **Taxa de aprendizado** - <https://ia.wiki.br/deep-learning/taxa-de-aprendizado>
- **Dropout** - <https://ia.wiki.br/deep-learning/dropout>
- **Early stopping (parada antecipada)** - <https://ia.wiki.br/deep-learning/early-stopping>
- **Overfitting (sobreajuste)** - <https://ia.wiki.br/machine-learning/overfitting>

</details>

<details>
<summary><strong>Aula 17 — Redes Convolucionais I — Fundamentos</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 24.
  - Cap. 24 (Convolutional Neural Nets): <https://visionbook.mit.edu/convolutional_neural_nets.html>
- **Szeliski (2022)** — Cap. 5 (Deep Learning). Detalhamento matemático dos mesmos componentes.
- **Prince (2023)** — Cap. 10 (Convolutional Networks). Referência didática e sistemática.
  - Cap. 10 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap10/10_3_2D_Convolution.ipynb>
- **D2L** — Cap. 6 (Convolutional Neural Networks). Implementação completa, incluindo LeNet.
  - **6 Redes Neurais Convolucionais** · Português  
    <https://pt.d2l.ai/chapter_convolutional-neural-networks/index.html>  
    Inglês · <https://d2l.ai/chapter_convolutional-neural-networks/>

**IA Wiki · Leituras complementares**

> Como o passo e o preenchimento alteram as dimensões do mapa de características?

- **Redes neurais convolucionais (CNN)** - <https://ia.wiki.br/deep-learning/redes-neurais-convolucionais>
- **Processamento de imagens** - <https://ia.wiki.br/visao-computacional/fundamentos-de-imagens>
- **Funções de ativação** - <https://ia.wiki.br/deep-learning/funcoes-de-ativacao>
- **Classificação de imagens** - <https://ia.wiki.br/visao-computacional/classificacao-de-imagens>
- **Tensor** - <https://ia.wiki.br/matematica/tensor>
- **Normalização em redes neurais** - <https://ia.wiki.br/deep-learning/normalizacao-em-redes-neurais>

</details>

<details>
<summary><strong>Aula 18 — Redes Convolucionais II — Arquiteturas Modernas</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 24 e Cap. 25.
  - Cap. 24 (Convolutional Neural Nets): <https://visionbook.mit.edu/convolutional_neural_nets.html>
  - Cap. 25 (Recurrent Neural Nets): <https://visionbook.mit.edu/recurrent_neural_nets.html>
- **Szeliski (2022)** — Cap. 5 (Deep Learning) e Cap. 6 (Recognition). ResNet, DenseNet e comparação de arquiteturas.
- **Prince (2023)** — Cap. 10 (Convolutional Networks) e Cap. 11 (Residual Networks and BatchNorm). Referência sistemática para conexões residuais e batch normalization.
  - Cap. 10 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap10/10_5_Convolution_For_MNIST.ipynb>
  - Cap. 11 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap11/11_2_Residual_Networks.ipynb>
- **D2L** — Cap. 7 (Modern Convolutional Neural Networks). AlexNet, VGG, NiN, GoogLeNet, ResNet/ResNeXt e DenseNet com implementação.
  - **7 Redes Neurais Convolucionais Modernas** · Português  
    <https://pt.d2l.ai/chapter_convolutional-modern/index.html>  
    Inglês · <https://d2l.ai/chapter_convolutional-modern/>

**IA Wiki · Leituras complementares**

> Por que uma conexão residual facilita o treinamento de redes profundas?

- **ResNet** - <https://ia.wiki.br/deep-learning/resnet>
- **Redes neurais convolucionais (CNN)** - <https://ia.wiki.br/deep-learning/redes-neurais-convolucionais>
- **Arquiteturas de redes neurais** - <https://ia.wiki.br/deep-learning/arquiteturas>
- **ImageNet** - <https://ia.wiki.br/visao-computacional/imagenet>
- **Desvanecimento e explosão do gradiente** - <https://ia.wiki.br/deep-learning/desvanecimento-do-gradiente>
- **Normalização em redes neurais** - <https://ia.wiki.br/deep-learning/normalizacao-em-redes-neurais>

</details>

<details>
<summary><strong>Aula 19 — Transferência de Aprendizagem e Fine-Tuning</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 37.
  - Cap. 37 (Transfer Learning and Adaptation): <https://visionbook.mit.edu/transfer_learning.html>
- **Szeliski (2022)** — Cap. 5 (Deep Learning) e Cap. 6 (Recognition). Estratégias de transferência no contexto de reconhecimento.
- **Prince (2023)** — Cap. 8 (Measuring Performance) e Cap. 9 (Regularization). Avaliação e generalização, regularização para fine-tuning.
  - Cap. 8 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap08/8_1_MNIST_1D_Performance.ipynb>
  - Cap. 9 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap09/9_5_Augmentation.ipynb>
  - **Material complementar (Further reading)** — Training and fine-tuning LLMs (Prince, material complementar): <https://www.borealisai.com/research-blogs/training-and-fine-tuning-large-language-models/> — pretraining, supervised fine-tuning, RLHF, DPO.
- **D2L** — Cap. 14.2 (Fine-Tuning). Procedimento passo a passo.
  - **13.2 Ajustes (fine-tuning)** · Português · D2L 0.17.1  
    <https://pt.d2l.ai/chapter_computer-vision/fine-tuning.html>  
    Inglês · <https://d2l.ai/chapter_computer-vision/fine-tuning.html>

**IA Wiki · Leituras complementares**

> Quando convém congelar o extrator de características e quando convém ajustar seus pesos?

- **Aprendizado por transferência** - <https://ia.wiki.br/deep-learning/aprendizado-por-transferencia>
- **ImageNet** - <https://ia.wiki.br/visao-computacional/imagenet>
- **Aumento de dados** - <https://ia.wiki.br/dados/aumento-de-dados>
- **Taxa de aprendizado** - <https://ia.wiki.br/deep-learning/taxa-de-aprendizado>
- **Overfitting (sobreajuste)** - <https://ia.wiki.br/machine-learning/overfitting>
- **Treinamento de redes neurais** - <https://ia.wiki.br/deep-learning/treinamento-de-redes-neurais>

</details>

<details>
<summary><strong>Aula 20 — Arquiteturas Eficientes e Edge AI</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 24 e Cap. 36.
  - Cap. 24 (Convolutional Neural Nets): <https://visionbook.mit.edu/convolutional_neural_nets.html>
  - Cap. 36 (Training for Robustness and Generality): <https://visionbook.mit.edu/data_augmentation.html>
- **Szeliski (2022)** — Cap. 5 (Deep Learning) e Cap. 6 (Recognition). MobileNet, convoluções separáveis, EfficientNet, compressão, poda, quantização e destilação.
- **Prince (2023)** — Cap. 10 (Convolutional Networks) e Cap. 11 (Residual Networks and BatchNorm). Fundamentos arquiteturais para eficiência.
  - Cap. 10 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap10/10_4_Downsampling_and_Upsampling.ipynb>
  - Cap. 11 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap11/11_3_Batch_Normalization.ipynb>
  - **Material complementar (Further reading)** — Speeding up inference in LLMs (Prince, material complementar): <https://www.borealisai.com/research-blogs/speeding-up-inference-in-transformers/> — problemas com transformers, attention-free transformers, complexidade, RWKV, linear transformers e performers, retentive network.
- **D2L** — Cap. 8 (Modern CNNs) e Cap. 5 (Computation). Arquiteturas modernas, hardware, GPUs e paralelismo.
  - **7 Redes Neurais Convolucionais Modernas** · Português  
    <https://pt.d2l.ai/chapter_convolutional-modern/index.html>  
    Inglês · <https://d2l.ai/chapter_convolutional-modern/>
  - **5 Computação** · Português  
    <https://pt.d2l.ai/chapter_builders-guide/index.html>  
    Inglês · <https://d2l.ai/chapter_builders-guide/>

**IA Wiki · Leituras complementares**

> Como medir o efeito da compressão sobre latência, memória e acurácia no dispositivo de destino?

- **Edge AI** - <https://ia.wiki.br/engenharia-de-ia/edge-ai>
- **Inferência de modelos** - <https://ia.wiki.br/engenharia-de-ia/inferencia-de-modelos>
- **Quantização** - <https://ia.wiki.br/engenharia-de-ia/quantizacao>
- **Poda de redes neurais** - <https://ia.wiki.br/engenharia-de-ia/poda-de-redes-neurais>
- **Destilação de conhecimento** - <https://ia.wiki.br/deep-learning/destilacao-de-conhecimento>
- **TPUs e aceleradores de IA** - <https://ia.wiki.br/engenharia-de-ia/tpus-e-aceleradores>

</details>

<details>
<summary><strong>Aula 21 — Detecção de Objetos I — Formulação, Métricas e Métodos Clássicos</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 50.
  - Cap. 50 (Object Recognition): <https://visionbook.mit.edu/object_recognition_v3.html>
- **Szeliski (2022)** — Cap. 6 (Recognition). Mesmos tópicos com detalhamento matemático e baselines (janelas deslizantes, HOG-SVM).
- **D2L** — Cap. 14.3–14.6. Formulação e implementação de anchors e detecção multiescala.
  - **13.3 Detecção de Objetos e Caixas Delimitadoras** · Português · D2L 0.17.1  
    <https://pt.d2l.ai/chapter_computer-vision/bounding-box.html>  
    Inglês · <https://d2l.ai/chapter_computer-vision/bounding-box.html>
  - **13.4 Caixas de Âncora** · Português · D2L 0.17.1  
    <https://pt.d2l.ai/chapter_computer-vision/anchor.html>  
    Inglês · <https://d2l.ai/chapter_computer-vision/anchor.html>
  - **13.5 Detecção de Objetos Multiescala** · Português · D2L 0.17.1  
    <https://pt.d2l.ai/chapter_computer-vision/multiscale-object-detection.html>  
    Inglês · <https://d2l.ai/chapter_computer-vision/multiscale-object-detection.html>

**IA Wiki · Leituras complementares**

> Como o limiar de sobreposição entre caixas afeta a contagem de verdadeiros positivos?

- **Detecção de objetos** - <https://ia.wiki.br/visao-computacional/deteccao-de-objetos>
- **Métricas de visão computacional** - <https://ia.wiki.br/visao-computacional/avaliacao-para-visao>
- **Processamento de imagens** - <https://ia.wiki.br/visao-computacional/fundamentos-de-imagens>
- **Máquinas de vetores de suporte (SVM)** - <https://ia.wiki.br/machine-learning/maquinas-de-vetores-de-suporte>
- **Precisão e revocação** - <https://ia.wiki.br/machine-learning/precisao-e-revocacao>
- **Classificação de imagens** - <https://ia.wiki.br/visao-computacional/classificacao-de-imagens>

</details>

<details>
<summary><strong>Aula 22 — Detecção de Objetos II — Detectores Profundos</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 50.
  - Cap. 50 (Object Recognition): <https://visionbook.mit.edu/object_recognition_v3.html>
- **Szeliski (2022)** — Cap. 6 (Recognition). Detalhamento das famílias e protocolos de treinamento/avaliação.
- **D2L** — Cap. 14.7 (SSD) e Cap. 14.8 (R-CNNs). Implementação do SSD e discussão da família R-CNN.
  - **13.7 Detecção Single Shot Multibox (SSD)** · Português · D2L 0.17.1  
    <https://pt.d2l.ai/chapter_computer-vision/ssd.html>  
    Inglês · <https://d2l.ai/chapter_computer-vision/ssd.html>
  - **13.8 Redes convolucionais baseadas em regiões (R-CNNs)** · Português · D2L 0.17.1  
    <https://pt.d2l.ai/chapter_computer-vision/rcnn.html>  
    Inglês · <https://d2l.ai/chapter_computer-vision/rcnn.html>

**IA Wiki · Leituras complementares**

> Como um detector produz caixas e escores? Que erros persistem após a supressão de detecções redundantes?

- **YOLO** - <https://ia.wiki.br/visao-computacional/yolo>
- **Detecção de objetos** - <https://ia.wiki.br/visao-computacional/deteccao-de-objetos>
- **Métricas de visão computacional** - <https://ia.wiki.br/visao-computacional/avaliacao-para-visao>
- **Redes neurais convolucionais (CNN)** - <https://ia.wiki.br/deep-learning/redes-neurais-convolucionais>
- **Precisão e revocação** - <https://ia.wiki.br/machine-learning/precisao-e-revocacao>
- **Funções de perda** - <https://ia.wiki.br/deep-learning/funcoes-de-perda>

</details>

<details>
<summary><strong>Aula 23 — Segmentação Profunda I — Segmentação Semântica</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 31 e Cap. 24.
  - Cap. 31 (Perceptual Grouping): <https://visionbook.mit.edu/perceptual_organization.html>
  - Cap. 24 (Convolutional Neural Nets): <https://visionbook.mit.edu/convolutional_neural_nets.html>
- **Szeliski (2022)** — Cap. 6 (Recognition) e Cap. 3 (Image Processing). FCN, U-Net, DeepLab, convoluções dilatadas, upsampling e funções de perda.
- **Prince (2012)** — Cap. 11 (Models for Grids). MRFs como base probabilística para segmentação.
- **Prince (2023)** — Cap. 10 (Convolutional Networks). Ferramentas convolucionais para segmentação.
  - Cap. 10 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap10/10_5_Convolution_For_MNIST.ipynb>
- **D2L** — Cap. 14.9–14.11. Implementação de FCN e convolução transposta.
  - **13.9 Segmentação Semântica e o Dataset** · Português · D2L 0.17.1  
    <https://pt.d2l.ai/chapter_computer-vision/semantic-segmentation-and-dataset.html>  
    Inglês · <https://d2l.ai/chapter_computer-vision/semantic-segmentation-and-dataset.html>
  - **13.10 Convolução Transposta** · Português · D2L 0.17.1  
    <https://pt.d2l.ai/chapter_computer-vision/transposed-conv.html>  
    Inglês · <https://d2l.ai/chapter_computer-vision/transposed-conv.html>
  - **13.11 Redes Totalmente Convolucionais (FCN)** · Português · D2L 0.17.1  
    <https://pt.d2l.ai/chapter_computer-vision/fcn.html>  
    Inglês · <https://d2l.ai/chapter_computer-vision/fcn.html>

**IA Wiki · Leituras complementares**

> Por que a acurácia por pixel pode ocultar falhas em classes pequenas?

- **Segmentação de imagens** - <https://ia.wiki.br/visao-computacional/segmentacao-de-imagens>
- **Métricas de visão computacional** - <https://ia.wiki.br/visao-computacional/avaliacao-para-visao>
- **Redes neurais convolucionais (CNN)** - <https://ia.wiki.br/deep-learning/redes-neurais-convolucionais>
- **Funções de perda** - <https://ia.wiki.br/deep-learning/funcoes-de-perda>
- **Entropia cruzada** - <https://ia.wiki.br/deep-learning/entropia-cruzada>
- **Desbalanceamento de classes** - <https://ia.wiki.br/machine-learning/desbalanceamento-de-classes>

</details>

<details>
<summary><strong>Aula 24 — Segmentação Profunda II — Instâncias e Segmentação Panóptica</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 31 e Cap. 34.
  - Cap. 31 (Perceptual Grouping): <https://visionbook.mit.edu/perceptual_organization.html>
  - Cap. 34 (Conditional Generative Models): <https://visionbook.mit.edu/conditional_generative_models.html>
- **Szeliski (2022)** — Cap. 6 (Recognition). Segmentação semântica vs. instâncias vs. panóptica, Mask R-CNN, métricas de máscara e Panoptic Quality.
- **D2L** — Cap. 14.8 (R-CNNs). Implementação do Mask R-CNN.
  - **13.8 Redes convolucionais baseadas em regiões (R-CNNs)** · Português · D2L 0.17.1  
    <https://pt.d2l.ai/chapter_computer-vision/rcnn.html>  
    Inglês · <https://d2l.ai/chapter_computer-vision/rcnn.html>

**IA Wiki · Leituras complementares**

> Como avaliar duas instâncias da mesma classe que o modelo reuniu em uma única máscara?

- **Segmentação de imagens** - <https://ia.wiki.br/visao-computacional/segmentacao-de-imagens>
- **Detecção de objetos** - <https://ia.wiki.br/visao-computacional/deteccao-de-objetos>
- **Métricas de visão computacional** - <https://ia.wiki.br/visao-computacional/avaliacao-para-visao>
- **Redes neurais convolucionais (CNN)** - <https://ia.wiki.br/deep-learning/redes-neurais-convolucionais>
- **YOLO** - <https://ia.wiki.br/visao-computacional/yolo>
- **Mecanismo de atenção** - <https://ia.wiki.br/deep-learning/mecanismo-de-atencao>

</details>

<details>
<summary><strong>Aula 25 — Estimação de Pose e Pontos-Chave</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 46 e Cap. 48.
  - Cap. 46 (Motion Estimation): <https://visionbook.mit.edu/motion_estimation_intro.html>
  - Cap. 48 (Optical Flow Estimation): <https://visionbook.mit.edu/optical_flow.html>
- **Szeliski (2022)** — Cap. 6 (Recognition) e Cap. 9 (Motion Estimation). Keypoints, mapas de calor, campos de afinidade, métodos top-down/bottom-up e rastreamento.
- **Prince (2012)** — Cap. 17 (Temporal Models) e Cap. 19 (Models for Shape). Dependências temporais e modelagem de forma.
  - **Material complementar (Further reading)** — Temporal models (Prince, material complementar): <https://drive.google.com/file/d/1rrzGNyZDjXQ3_9ZqCGDmRMM3GYtHSBvj/view> — filtro de Kalman, suavização, filtro de Kalman estendido, unscented, filtragem de partículas.

**IA Wiki · Leituras complementares**

> Como a escala da pessoa e a oclusão de articulações afetam a avaliação dos pontos-chave?

- **Estimativa de pose** - <https://ia.wiki.br/visao-computacional/estimativa-de-pose>
- **Detecção de objetos** - <https://ia.wiki.br/visao-computacional/deteccao-de-objetos>
- **Métricas de visão computacional** - <https://ia.wiki.br/visao-computacional/avaliacao-para-visao>
- **Visão 3D** - <https://ia.wiki.br/visao-computacional/visao-3d>
- **Compreensão de vídeo** - <https://ia.wiki.br/visao-computacional/compreensao-de-video>
- **Métricas de regressão** - <https://ia.wiki.br/machine-learning/metricas-de-regressao>

</details>

<details>
<summary><strong>Aula 26 — Atenção e Transformers em Visão</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 26.
  - Cap. 26 (Transformers): <https://visionbook.mit.edu/transformers.html>
- **Szeliski (2022)** — Cap. 5 (Deep Learning) e Cap. 6 (Recognition). Mecanismos de atenção e aplicações em ViT, Swin, DETR e CLIP.
- **Prince (2023)** — Cap. 12 (Transformers). Referência didática e sistemática para o bloco Transformer.
  - Cap. 12 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap12/12_1_Self_Attention.ipynb>
  - **Material complementar (Further reading)** — Transformers I (Prince, material complementar): <https://www.borealisai.com/en/blog/tutorial-14-transformers-i-introduction/> — dot-product self-attention, scaled dot-product, codificação posicional, múltiplas cabeças, bloco Transformer, encoders, decoders, encoder-decoders.
  - **Material complementar (Further reading)** — Transformers II (Prince, material complementar): <https://www.borealisai.com/en/blog/tutorial-16-transformers-ii-extensions/> — position embeddings sinusoidais e aprendidos, extensão para sequências longas, redução da matriz de atenção, atenção esparsa, kernelização, atenção como RNN, hypernetwork, routing, grafos, convoluções, gating, memória.
  - **Material complementar (Further reading)** — Transformers III (Prince, material complementar): <https://www.borealisai.com/en/blog/tutorial-17-transformers-iii-training/> — truques para treinar transformers, remoção de layer normalization, balanceamento de dependências residuais, redução de variância do otimizador, treinamento de transformers profundos em datasets pequenos.
  - **Material complementar (Further reading)** — Intro to LLMs (Prince, material complementar): <https://www.borealisai.com/research-blogs/a-high-level-overview-of-large-language-models/> — visão geral de LLMs, pretraining, instruction fine-tuning, RLHF.
- **D2L** — Cap. 10 (Attention) e Cap. 11 (Transformers). Implementação executável.
  - **10 Atenção** · Português  
    <https://pt.d2l.ai/chapter_attention/index.html>  
    Inglês · <https://d2l.ai/chapter_attention/>
  - **11.5 Vision Transformer (ViT)** · Português  
    <https://pt.d2l.ai/chapter_transformers/vision-transformer.html>  
    Inglês · <https://d2l.ai/chapter_transformers/vision-transformer.html>

**IA Wiki · Leituras complementares**

> Como a atenção relaciona regiões distantes da imagem e como isso difere da convolução local?

- **Mecanismo de atenção** - <https://ia.wiki.br/deep-learning/mecanismo-de-atencao>
- **Transformer** - <https://ia.wiki.br/deep-learning/transformer>
- **Vision transformer (ViT)** - <https://ia.wiki.br/visao-computacional/vision-transformer>
- **Redes neurais convolucionais (CNN)** - <https://ia.wiki.br/deep-learning/redes-neurais-convolucionais>
- **Embeddings** - <https://ia.wiki.br/deep-learning/embeddings>
- **ResNet** - <https://ia.wiki.br/deep-learning/resnet>

</details>

[Voltar às leituras](#leituras) · [Início](#vmac)

<a name="bloco-4"></a>

### Bloco 4 · Modelos contemporâneos, explicabilidade e integração

<details>
<summary><strong>Aula 27 — Aprendizagem Auto-Supervisionada</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 30.
  - Cap. 30 (Representation Learning): <https://visionbook.mit.edu/representation_learning.html>
- **Szeliski (2022)** — Cap. 5 (Deep Learning) e Cap. 6 (Recognition). Estratégias de auto-supervisão.
- **Prince (2023)** — Cap. 14 (Unsupervised Learning). Referência sistemática para aprendizagem contrastiva e pretext tasks.

**IA Wiki · Leituras complementares**

> Quais transformações preservam a identidade semântica de um par positivo?

- **Aprendizado autossupervisionado** - <https://ia.wiki.br/deep-learning/aprendizado-autossupervisionado>
- **Aprendizado contrastivo** - <https://ia.wiki.br/deep-learning/aprendizado-contrastivo>
- **Aumento de dados** - <https://ia.wiki.br/dados/aumento-de-dados>
- **Aprendizado por transferência** - <https://ia.wiki.br/deep-learning/aprendizado-por-transferencia>
- **Embeddings** - <https://ia.wiki.br/deep-learning/embeddings>
- **Similaridade de cosseno** - <https://ia.wiki.br/matematica/similaridade-de-cosseno>

</details>

<details>
<summary><strong>Aula 28 — Modelos Generativos para Visão</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 32, Cap. 33 e Cap. 34.
  - Cap. 32 (Generative Models): <https://visionbook.mit.edu/generative_models.html>
  - Cap. 33 (Generative Modeling Meets Representation Learning): <https://visionbook.mit.edu/generative_modeling_and_rep_learning.html>
  - Cap. 34 (Conditional Generative Models): <https://visionbook.mit.edu/conditional_generative_models.html>
- **Szeliski (2022)** — Cap. 5 (Deep Learning) e Cap. 14 (Image-Based Rendering). VAEs, GANs, difusão, restauração e super-resolução.
- **Prince (2023)** — Cap. 15 (GANs), Cap. 16 (Normalizing Flows), Cap. 17 (Variational Autoencoders) e Cap. 18 (Diffusion Models). Um capítulo dedicado a cada família.
  - Cap. 15 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap15/15_1_GAN_Toy_Example.ipynb>
  - Cap. 16 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap16/16_1_1D_Normalizing_Flows.ipynb>
  - Cap. 17 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap17/17_1_Latent_Variable_Models.ipynb>
  - Cap. 18 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap18/18_1_Diffusion_Encoder.ipynb>
  - **Material complementar (Further reading)** — ODEs and SDEs in machine learning (Prince, material complementar): <https://rbcborealis.com/research-blogs/odes-and-sdes-for-machine-learning/> — ODEs, SDEs, ODEs e descida de gradiente, SDEs em SGD, ODEs em redes residuais, ODEs e SDEs em modelos de difusão, physics-informed machine learning.
- **D2L** — Redes adversárias generativas (GANs). Implementação de GANs e DCGANs.
  - **16 Redes Adversárias Generativas** · Português  
    <https://pt.d2l.ai/chapter_generative-adversarial-networks/index.html>  
    Inglês · <https://d2l.ai/chapter_generative-adversarial-networks/index.html>

**IA Wiki · Leituras complementares**

> Como diferem os objetivos de treinamento de autoencodificadores variacionais, redes adversárias e modelos de difusão?

- **Autoencoders variacionais (VAE)** - <https://ia.wiki.br/ia-generativa/autoencoders-variacionais>
- **Redes adversárias generativas (GAN)** - <https://ia.wiki.br/ia-generativa/redes-adversarias-generativas>
- **Modelos de difusão** - <https://ia.wiki.br/ia-generativa/modelos-de-difusao>
- **IA generativa** - <https://ia.wiki.br/ia-generativa>
- **Espaço latente** - <https://ia.wiki.br/deep-learning/espaco-latente>
- **Teoria da informação** - <https://ia.wiki.br/matematica/teoria-da-informacao>

</details>

<details>
<summary><strong>Aula 29 — Reconstrução Neural: NeRF e Campos Neurais</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 45.
  - Cap. 45 (Radiance Fields): <https://visionbook.mit.edu/nerf.html>
- **Szeliski (2022)** — Cap. 14 (Image-Based Rendering), seção 14.6 (Neural rendering). Detalhamento matemático do mesmo território.

**IA Wiki · Leituras complementares**

> Como cada representação sintetiza uma nova vista a partir de câmeras com poses conhecidas?

- **NeRF** - <https://ia.wiki.br/visao-computacional/nerf>
- **Visão 3D** - <https://ia.wiki.br/visao-computacional/visao-3d>
- **Gaussian splatting** - <https://ia.wiki.br/visao-computacional/gaussian-splatting>
- **Redes neurais artificiais** - <https://ia.wiki.br/deep-learning/redes-neurais>
- **Processamento de imagens** - <https://ia.wiki.br/visao-computacional/fundamentos-de-imagens>
- **Otimização matemática** - <https://ia.wiki.br/matematica/otimizacao-matematica>

</details>

<details>
<summary><strong>Aula 30 — Modelos Multimodais e Modelos Fundacionais</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 51.
  - Cap. 51 (Learning Visual Representations from Language Supervision): <https://visionbook.mit.edu/VLMs.html>
- **Szeliski (2022)** — Cap. 5 (Deep Learning) e Cap. 6 (Recognition). Representações conjuntas imagem-linguagem.
- **Prince (2023)** — Cap. 12 (Transformers). Base arquitetural para modelos multimodais.
  - Cap. 12 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap12/12_2_Multihead_Self_Attention.ipynb>
  - **Material complementar (Further reading)** — Intro to LLMs (Prince, material complementar): <https://www.borealisai.com/research-blogs/a-high-level-overview-of-large-language-models/> — visão geral de LLMs, pretraining, instruction fine-tuning, RLHF, LLMs notáveis, LLMs sem treinamento do zero.

**IA Wiki · Leituras complementares**

> Como o texto orienta a classificação no CLIP e como uma indicação espacial orienta a segmentação?

- **Modelos de visão e linguagem (VLM)** - <https://ia.wiki.br/visao-computacional/modelos-de-visao-e-linguagem>
- **CLIP** - <https://ia.wiki.br/visao-computacional/clip>
- **Modelos de fundação** - <https://ia.wiki.br/ia-generativa/modelos-de-fundacao>
- **IA multimodal** - <https://ia.wiki.br/ia-generativa/ia-multimodal>
- **Segmentação de imagens** - <https://ia.wiki.br/visao-computacional/segmentacao-de-imagens>
- **Similaridade de cosseno** - <https://ia.wiki.br/matematica/similaridade-de-cosseno>

</details>

<details>
<summary><strong>Aula 31 — Explicabilidade de Redes Profundas, Reprodutibilidade e Síntese Integradora</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 4 e Cap. 35.
  - Cap. 4 (Computer Vision and Society): <https://visionbook.mit.edu/fairness.html>
  - Cap. 35 (Data Bias and Shift): <https://visionbook.mit.edu/bias_and_shift.html>
- **Szeliski (2022)** — Cap. 1 (Preliminaries) e Cap. 15 (Conclusion). Ética, transparência e síntese conclusiva.
- **Prince (2023)** — Cap. 8 (Measuring Performance) e Cap. 21 (Deep Learning and Ethics). Métricas, generalização, ética, vieses e responsabilidade.
  - Cap. 8 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap08/8_2_Bias_Variance_Trade_Off.ipynb>
  - Cap. 21 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap21/21_1_Bias_Mitigation.ipynb>

**IA Wiki · Leituras complementares**

> Como testar a estabilidade de uma explicação e registrar as condições necessárias para repetir o experimento?

- **Explicabilidade (XAI)** - <https://ia.wiki.br/ia-responsavel/explicabilidade>
- **SHAP** - <https://ia.wiki.br/ia-responsavel/shap>
- **LIME** - <https://ia.wiki.br/ia-responsavel/lime>
- **Explicações contrafactuais** - <https://ia.wiki.br/ia-responsavel/explicacoes-contrafactuais>
- **Rastreamento de experimentos** - <https://ia.wiki.br/engenharia-de-ia/rastreamento-de-experimentos>
- **Model cards e system cards** - <https://ia.wiki.br/ia-responsavel/model-cards>

</details>

<details>
<summary><strong>Aula 32 — Ética, Vieses e Transparência; Apresentação dos Projetos Finais</strong></summary>

- **Torralba, Isola & Freeman (2024)** — Cap. 4.
  - Cap. 4 (Computer Vision and Society): <https://visionbook.mit.edu/fairness.html>
- **Szeliski (2022)** — Cap. 1 (Preliminaries) e Cap. 15 (Conclusion). Abertura e fechamento ético da obra.
- **Prince (2023)** — Cap. 21 (Deep Learning and Ethics). Referência sistemática para vieses, privacidade, transparência e responsabilidade.
  - Cap. 21 (notebook): <https://github.com/udlbook/udlbook/blob/main/Notebooks/Chap21/21_1_Bias_Mitigation.ipynb>

**IA Wiki · Leituras complementares**

> Que evidências sobre dados, erros por grupo e limitações de uso sustentam as conclusões do projeto?

- **Viés algorítmico** - <https://ia.wiki.br/ia-responsavel/vies-algoritmico>
- **Equidade algorítmica** - <https://ia.wiki.br/ia-responsavel/equidade-algoritmica>
- **Auditoria algorítmica** - <https://ia.wiki.br/ia-responsavel/auditoria-algoritmica>
- **Model cards e system cards** - <https://ia.wiki.br/ia-responsavel/model-cards>
- **Documentação de datasets** - <https://ia.wiki.br/dados/documentacao-de-datasets>
- **Rastreamento de experimentos** - <https://ia.wiki.br/engenharia-de-ia/rastreamento-de-experimentos>

</details>

[Voltar às leituras](#leituras) · [Início](#vmac)

Material revisado em 12/2016 com auxílio de ferramentas de IA.