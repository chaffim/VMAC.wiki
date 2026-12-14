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