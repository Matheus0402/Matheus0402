<div align="center">

<img src="./assets/banner.svg" alt="José Matheus Cristo — Computer Engineering Student" width="100%"/>

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/josematheuscristo/)
[![GitHub](https://img.shields.io/badge/GitHub-Matheus0402-24292F?style=flat-square&logo=github&logoColor=white)](https://github.com/Matheus0402)

[Português](#sobre-mim) · [English](#about-me)

</div>

## Sobre mim

Sou estudante do **6º período de Engenharia de Computação na UTFPR — campus Apucarana**. Tenho interesse em desenvolver soluções de software, explorar inteligência artificial e aprofundar meus conhecimentos em dados e sistemas.

Meus projetos acadêmicos envolvem programação em C e Python, estruturas de dados, sistemas operacionais e desenvolvimento orientado a objetos.

**Áreas de interesse:** Inteligência Artificial · Engenharia de Dados · Desenvolvimento Back-end.

## About me

I'm a sixth-semester **Computer Engineering undergraduate at the Federal University of Technology – Paraná (UTFPR), Apucarana campus**, Brazil. I'm interested in building software solutions and deepening my understanding of artificial intelligence, data and computer systems.

My academic projects involve C and Python programming, data structures, operating systems and object-oriented development.

**Areas of interest:** Artificial Intelligence · Data Engineering · Back-end Development.

## Tecnologias | Tech stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-24292F?style=for-the-badge&logo=github&logoColor=white)
![Tkinter](https://img.shields.io/badge/Tkinter-3776AB?style=for-the-badge&logo=python&logoColor=white)

</div>

**Fundamentos / Foundations:** estruturas de dados (data structures), algoritmos (algorithms), POO (OOP), IPC, concorrência (concurrency), testes (testing).

## Pesquisa acadêmica | Academic research

### Monitoramento de ruído ocupacional e verificação automática de EPI

**Pesquisa em equipe / Team research** · Análise de Sistemas Lineares (SLCO4A) · UTFPR, 2026/2

Estudo de caso sobre o ruído de uma linha de costura de bonés, contextualizado em Apucarana. Integra processamento digital de sinais, ponderação A derivada da função de transferência, análise espectral de Welch, STFT, wavelets e visão computacional para verificar protetores auriculares quando o gatilho de ruído é ativado.

*Case study combining digital signal processing, A-weighting, spectral and time-frequency analysis, and computer vision to check hearing protection in a simulated cap sewing line.*

| Resultado / Result | Valor / Value |
| --- | ---: |
| Cenários sintéticos / Synthetic scenarios | 5 |
| F1 do gatilho com histerese / Hysteresis trigger F1 | 0.96 |
| F1 da classe sem protetor / No-hearing-protection class F1 (2D wavelet + color, Random Forest) | 0.76 |
| Erro médio nas fundamentais de oito máquinas simuladas / Mean fundamental frequency error | 0.11 Hz |

**Tecnologias / Technologies:** Python · OpenCV · Fourier · STFT · Wavelets · Random Forest · SVM · YuNet.

**Autores / Authors:** Felipe Caruzzo Rosini, João Victor Lourenço, João Vitor Prissão Oliveira, José Matheus Cristo e Pedro Cavalcante Antunes.

Protótipo acadêmico: ruído industrial sintético, referência de nível por aplicativo e ensaios de câmera com uma pessoa em um ambiente. Não substitui instrumentação certificada nem avaliação ocupacional profissional.

*Academic prototype, not a certified occupational safety instrument.*

**[Meu repositório / My fork](https://github.com/Matheus0402/monitor-ruido-epi)** · [Repositório original do grupo / Original team repository](https://github.com/Caruzz0o/monitor-ruido-epi)

### Análise Comparativa Experimental: O Impacto do Custo das Instruções Práticas em Algoritmos O(n²)

**Autor / Author:** José Matheus Cristo · Estrutura de Dados 2 · UTFPR

Estudo experimental individual sobre Bubble Sort e Insertion Sort, implementados em C. A pesquisa compara tempo de execução, comparações, movimentações de elementos e consumo de memória do processo em vetores aleatórios, ordenados e inversos, com tamanhos de 10.000 a 50.000 elementos.

*Individual experimental study comparing Bubble Sort and Insertion Sort in C, measuring execution time, comparisons, element movements and process memory usage across random, sorted and reverse-sorted inputs.*

| Resultado / Result (50,000 elements) | Bubble Sort | Insertion Sort | Speedup |
| :--- | ---: | ---: | ---: |
| Aleatório / Random | 6,658.03 ms | 2,068.43 ms | 3.22× |
| Inverso / Reverse-sorted | 6,362.94 ms | 4,122.38 ms | 1.54× |

**Métodos / Methods:** C · GCC (-O0) · Windows QueryPerformanceCounter · PSAPI · Benchmarking · Análise de complexidade / Complexity analysis.

Os resultados referem-se ao ambiente e às implementações avaliadas no artigo; não representam uma garantia universal de desempenho.  
*Results are specific to the tested implementations and environment.*

**[Repositório do projeto / Research repository](https://github.com/Matheus0402/sorting-algorithms-benchmark)** · [Artigo completo / Full paper (PDF)](https://github.com/Matheus0402/sorting-algorithms-benchmark/blob/main/docs/artigo.pdf) · [Apresentação / Slides](https://github.com/Matheus0402/sorting-algorithms-benchmark/blob/main/docs/apresentacao.pdf) · [Dados / Data](https://github.com/Matheus0402/sorting-algorithms-benchmark/tree/main/data) · [Código / Source](https://github.com/Matheus0402/sorting-algorithms-benchmark/blob/main/src/comparacao.c)

## Projetos em destaque | Featured projects

| Projeto / Project | Descrição / Description | Linguagem |
| :--- | :--- | :---: |
| [Sistema de gestão de eventos](https://github.com/Matheus0402/ProjetoFinalPOO) | Gestão de eventos com Tkinter, arquitetura de domínio e padrões Observer, Factory e State. <br> *Campus event management with a GUI, domain modeling and design patterns.* | Python |
| [Concorrência com processos](https://github.com/Matheus0402/concorrencia-com-processos-C) | Produtor-consumidor e jantar dos filósofos com memória compartilhada, mutexes e semáforos. <br> *Producer-consumer and dining philosophers using shared memory and POSIX synchronization.* | C |
| [Índice secundário — ED2](https://github.com/Matheus0402/indice-secundario-ED2) | Indexação e consulta de registros musicais, com testes automatizados. <br> *Secondary indexing, record retrieval and automated tests.* | Python |
| [Sistema de empréstimos da Atlética](https://github.com/Matheus0402/Projeto_Atletica) | Gestão de estoque e empréstimos esportivos com classes abstratas, herança e regras de negócio. <br> *Sports equipment loan management with object-oriented modeling.* | Python |

Projetos acadêmicos desenvolvidos em equipe, com créditos nos respectivos repositórios.  
*Academic team projects; contributors are credited in their respective repositories.*

## Portfólio e atividade | Portfolio & activity

<div align="center">

<img src="./assets/portfolio-overview.svg" alt="6 projetos acadêmicos em destaque: 4 em Python e 2 em C" width="100%"/>

</div>

<sub>Resumo dos projetos acadêmicos destacados neste perfil, atualizado em dezembro de 2026. Não representa as estatísticas globais da conta. / Snapshot of featured academic projects, December 2026; not account-wide statistics.</sub>

[Histórico de contribuições / Live contribution history](https://github.com/Matheus0402#contribution-graph) · [Todos os repositórios / All repositories](https://github.com/Matheus0402?tab=repositories)

## Contato | Let's connect

Aberto a conexões, aprendizado e oportunidades de estágio em tecnologia.  
*Open to networking, learning and internship opportunities in technology.*

[LinkedIn — José Matheus Cristo](https://www.linkedin.com/in/josematheuscristo/)

---

<div align="center"><sub>Always learning. Always building.</sub></div>
