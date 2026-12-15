<a id="unb"></a>
![VMAC — Visão de Máquina e Aprendizagem Computacional](https://github.com/chaffim/VMAC/blob/main/logos/logo_VMAC_Prof_Marcus_Chaffim_web_256cores.png?raw=true)

# VMAC

**Visão de Máquina e Aprendizagem Computacional ([VMAC](https://github.com/chaffim/VMAC))**
<br />

*Disciplina Optativa de Graduação em Engenharia Eletrônica da Universidade de Brasília - UnB*

---

> **Prof. Marcus Chaffim** - [UnB](https://www.unb.br/) | [FCTE](https://fcte.unb.br/) | [Engenharia Eletrônica](https://eletronica.unb.br/) | [SIGAA](https://sigaa.unb.br/sigaa/public/docente/portal.jsf?siape=1901903) | [GitHub](https://github.com/chaffim/unb)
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

[Repositório VMAC](https://github.com/chaffim/VMAC) | [Programa](#programa) | [Bibliografia](#bibliografia) | [Avaliação](https://github.com/chaffim/VMAC/wiki/Sobre#avalia%C3%A7%C3%A3o--vmac-fga0261) | [Projeto final](https://github.com/chaffim/VMAC/wiki/Sobre#projeto-final) | [Leituras das 32 aulas](https://github.com/chaffim/VMAC/wiki/Leituras)


[[ ↑ Topo ](#unb)]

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


[[ ↑ Topo ](#unb)]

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


[[ ↑ Topo ](#unb)]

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


[[ ↑ Topo ](#unb)]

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

[[ ↑ Topo ](#unb)]

Material revisado em 12/2016 com auxílio de ferramentas de IA.
