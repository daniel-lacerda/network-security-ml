# Network Security ML

[English](README.md) | Português (BR)

Três estudos de caso de detecção de ameaças de rede com machine learning, cada
um correspondendo a uma realidade de dados diferente do trabalho de segurança:
**detecção não supervisionada de intrusão** quando não existem rótulos de
ataque, **classificação supervisionada de phishing** quando existem, e
**forense de fluxos em larga escala** quando a pergunta não é "treine um
modelo", e sim "encontre o atacante em 105,7 milhões de linhas". Todos os
números abaixo vêm de células executadas dos notebooks versionados neste
repositório.

## Resultados em resumo

| Estudo | Dados | Método | Resultado principal |
|---|---|---|---|
| [01 — Detecção de intrusão](01-intrusion-detection/) | CICIDS2017, 2,83M fluxos | Isolation Forest treinado só em tráfego benigno | Precisão 0,79 com 2,6% de FPR após ajuste de threshold |
| [02 — Detecção de phishing](02-phishing-detection/) | UCI Phishing Websites, 11.055 sites | Regressão logística vs. árvore de decisão vs. random forest | RF: acurácia 0,967, F1 0,971 |
| [03 — Forense de rede](03-network-forensics/) | 105,7M registros de fluxo | Agregações pandas guiadas por hipótese | Host exfiltrador e porta de canal encoberto identificados |

## 01 — Detecção não supervisionada de intrusão

**Problema.** Detectar ataques em tráfego de rede sem treinar com rótulos de
ataque — o cenário realista de produção, onde ataques rotulados só existem
depois do fato.

**Dados.** [CICIDS2017](https://www.unb.ca/cic/datasets/ids-2017.html)
(Canadian Institute for Cybersecurity, UNB): 2.830.743 fluxos em cinco dias de
captura, 19,7% de ataques em 14 classes (DoS/DDoS, port scan, força bruta,
ataques web, infiltração, botnet), com 78 features de nível de fluxo.

**Método.** Isolation Forest ajustado exclusivamente sobre fluxos benignos do
treino, o que o torna um detector de novidade. O threshold padrão de decisão
produz F1 0,474 com inviáveis 11,9% de falsos positivos, então o ponto de
operação é movido aplicando o threshold no percentil 10 do score de anomalia.

**Resultados.** O ajuste de threshold eleva a precisão de 0,49 para **0,79**
e corta o FPR de 11,9% para **2,6%** (recall 0,40, F1 0,535) — a troca certa
para uma fila de alertas triada por humanos. O detalhamento por classe é o
achado de verdade:

- Bem detectados: Heartbleed (100%), Infiltration (91,7%), DoS/DDoS
  volumétricos (33–64%) — ataques que distorcem as estatísticas de fluxos
  individuais.
- Quase invisíveis: PortScan (0,1%), SSH-Patator (0,1%), FTP-Patator e
  ataques web (0%) — ataques cujos fluxos são individualmente normais. Uma
  sonda de scan ou um login malsucedido só parece anômalo no agregado, entre
  fluxos, algo que um modelo por fluxo não consegue representar.

Essa fronteira — ataques que distorcem fluxos vs. ataques com assinatura
por fluxo de aparência benigna — é o limite honesto da detecção de anomalia
por fluxo, e motiva agregar por host de origem em janelas de tempo como
próximo passo.

## 02 — Classificação de sites de phishing

**Problema.** Classificar sites como phishing ou legítimos a partir de
features extraíveis sem julgamento manual: formato da URL, estado do
certificado, comportamento das âncoras, metadados de domínio.

**Dados.** [UCI Phishing Websites](https://archive.ics.uci.edu/dataset/327/phishing+websites)
(Mohammad, McCluskey & Thabtah): 11.055 sites, 30 features categóricas
codificadas como -1/0/1, classes quase balanceadas.

**Método.** Três modelos ao longo do eixo de capacidade — regressão logística,
árvore de decisão, random forest — com split treino/teste fixo e seeds para
reprodutibilidade, mais leitura de importância de features e um experimento de
limitação de profundidade.

**Resultados.**

| Modelo | Acurácia | F1 |
|---|---|---|
| Regressão logística | 0,9245 | 0,9339 |
| Árvore de decisão | 0,9575 | 0,9625 |
| Random forest | **0,9670** | **0,9712** |
| RF, 200 árvores, max_depth=10 | 0,9507 | 0,9573 |

A diferença de 3–4 pontos entre o modelo linear e as árvores quantifica quanto
do sinal de phishing vive em interações entre features. Duas features dominam
a importância (estado do SSL 0,33, URLs das âncoras 0,25), em linha com a
intuição de um analista. A última linha é um resultado honesto e deliberado:
limitar a profundidade das árvores — um reflexo comum de regularização —
piorou a floresta, porque o bagging já controla a variância e o limite removeu
capacidade que o problema estava usando. Mudanças de hiperparâmetro são
experimentos, não upgrades.

## 03 — Forense de exfiltração de rede

**Problema.** Dado apenas metadados de fluxo (timestamp, src, dst, porta,
bytes) de uma rede corporativa sob ataque, identificar quem está exfiltrando
dados e por qual canal.

**Dados.** 105,7M registros de fluxo do desafio de análise de rede
"Wildcard 400" do Trend Micro CTF 2019 (espelhado
[neste notebook do Kaggle](https://www.kaggle.com/code/hawkcurry/data-analysis-for-network-security-101-questions)).
O CSV de ~5 GB não é redistribuído; o notebook preserva os outputs da execução
original. A análise é pandas puro — nesse tamanho o dataset ainda cabe em
memória numa máquina grande, e cada pergunta se reduz a um group-by.

**Método e achados.** Agregação guiada por hipótese: classificar a direção do
tráfego pelas faixas de IP e testar um comportamento de atacante por pergunta.

- Linha de base: 2,36 TB no total — inbound 55,5%, outbound 29,9%, interno
  14,6%.
- Concentração de volume: o host `13.37.84.125` enviou **10,6 GB** para fora,
  muito acima de qualquer outro — consistente com exfiltração sistemática.
- Corte por hora do dia: o mesmo host move **7,9 GB** fora do horário
  comercial (9h–17h), apontando para uma transferência agendada e
  automatizada.
- Concentração por porta: ranquear portas pelo maior remetente único expõe a
  **porta 36** (sem serviço padrão) carregando ~2 GB numa transferência
  unidirecional — perfil de canal encoberto análogo à exfiltração via DNS.

Sem inspeção de payload, sem assinaturas: classificação de direção, group-bys
e uma métrica de concentração isolam o ator.

## Como executar

```bash
git clone https://github.com/daniel-lacerda/network-security-ml
cd network-security-ml
python -m venv .venv && source .venv/bin/activate   # ou: uv venv .venv
pip install -r requirements.txt                     # ou: uv pip install -r requirements.txt
```

Os datasets não são versionados (ver `.gitignore`); cada notebook espera seus
dados no diretório `data/` do projeto:

- **01** — CICIDS2017 "MachineLearningCSV": solicite pela
  [página do CIC](https://www.unb.ca/cic/datasets/ids-2017.html) (os downloads
  ficam atrás de um formulário; existem espelhos comunitários dos oito CSVs
  `MachineLearningCVE`, por exemplo
  [no Hugging Face](https://huggingface.co/datasets/c01dsnap/CIC-IDS2017)).
  Coloque os CSVs em `01-intrusion-detection/data/MachineLearningCVE/`.
- **02** — [zip do UCI Phishing Websites](https://archive.ics.uci.edu/static/public/327/phishing+websites.zip):
  extraia `Training Dataset.arff` para `02-phishing-detection/data/`.
- **03** — não é re-executável sem o CSV de ~5 GB do CTF; o notebook é
  distribuído com seus outputs e foi feito para ser lido.

Depois execute os notebooks de cima a baixo (`jupyter lab` ou
`jupyter nbconvert --to notebook --execute`). O notebook 01 precisa de cerca
de 8 GB de RAM e alguns minutos para a floresta.

## Fontes e licenças dos dados

- **CICIDS2017** — Canadian Institute for Cybersecurity, University of New
  Brunswick. Sharafaldin, Lashkari & Ghorbani, *Toward Generating a New
  Intrusion Detection Dataset and Intrusion Traffic Characterization*,
  ICISSP 2018. [Página do dataset](https://www.unb.ca/cic/datasets/ids-2017.html).
- **Phishing Websites** — Mohammad, R. & McCluskey, L., UCI Machine Learning
  Repository, [doi:10.24432/C51W2X](https://doi.org/10.24432/C51W2X).
- **Dataset de forense de fluxos** — Trend Micro CTF 2019, desafio
  "Wildcard 400"; disponível via
  [Kaggle](https://www.kaggle.com/code/hawkcurry/data-analysis-for-network-security-101-questions).

Todos os datasets pertencem aos seus respectivos donos e não são
redistribuídos aqui.

Desenvolvido como parte da pós-graduação em Ciência de Dados da UFMG
(Universidade Federal de Minas Gerais).

## Licença

Código e texto sob licença MIT — ver [LICENSE](LICENSE).
