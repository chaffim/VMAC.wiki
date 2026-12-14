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

Material revisado em 12/2016 com auxílio de ferramentas de IA.
