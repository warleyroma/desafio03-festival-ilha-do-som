# Desafio 03: O Mistério do Festival Ilha do Som

Repositório da equipe para o desafio de análise de dados e automação do **Festival Ilha do Som** (dias **14/11/2026** e **15/11/2026**).

# Equipe Preditiva Team
- ELCIO DA SILVA PEREIRA JÚNIOR -> Trilha Ciência de Dados
- ISRAEL MONTEIRO ARAÚJO -> Trilha Ciência de Dados
- LIEDSON PEREIRA BRANDÃO -> Trilha Ciência de Dados
- RAFAEL HENRIQUE GOMES SILVA -> Trilha Ciência de Dados
- WARLEYSON COSTA ROMA -> Trilha Ciência de Dados
- DAVI RAMOS DE ALCÂNTARA -> Automação com AI

## Modelo de Entrega Final do Desafio
### 1. Estrutura Esperada de Arquivos no Repositório

```text
desafio03-festival-ilha-do-som/
├── dados/
│   ├── vendas_tratada.csv                   # Base de vendas limpa e validada (128 registros) [✅]
│   ├── cruzamento.csv                       # Adiciona cruzamento vendas x relatos e diagnostico do ponto critico [✅]
│   └── relatos.csv                          # Base consolidada de feedback e tags tratadas [✅]
├── imagens/
│   ├── evolucao_vendas.png
│   ├── faturamento_faixa_horaria.png   
│   ├── mapa_relatos.png 
│   └── mapa_vendas.png      
├── analise/
│  ├── planilhas_squad.csv                   # planilha com abas Vendas, Relatos, Cruzamento e Resumo e os mapas de calor [✅]
│  ├── analise.ipynb                         # Notebook principal de ETL e diagnóstico de vendas [✅]
│  ├── cruzamento_israel.ipynb               # Adiciona cruzamento vendas x relatos e diagnostico do ponto critico [✅]
│  ├── analise_realatos_elcio.csv            # adiciona analise de relatos [✅]
│  ├── mapa_calor_liedson.ipynb.ipynb.csv    # adiciona mapas de calor e analise exploratoria [✅]
│  └── requirements.txt                      # Dependências Python do projeto [✅]
└── README.md                                # Documentação geral, status do squad e guia de execução [✅]
```

### 2. Componentes Obrigatórios da Entrega

* **Bases Tratadas (`dados/`):** arquivos CSV limpos, sem duplicatas, com chaves padronizadas (`setor` / `Local` e `faixa_horaria`) prontas para cruzamento.
* **Notebooks Reproduzíveis (`.ipynb`):** códigos comentados, com saídas visíveis e executáveis no Google Colab sem dependência de caminhos locais privados.
* **Planilha Consolidada:** aba `Resumo` preenchida com os principais indicadores quantitativos, cruzamento `vendas × feedback`, diagnóstico dos gargalos críticos e recomendações práticas para a próxima edição do festival.
* **Automação IA:** fluxo funcional demonstrando a ingestão/classificação dos relatos dos participantes.

# 1. Etapa de ETL e Qualidade de Vendas - Warleyson

### 1.1 Coleta e Diagnóstico Preliminar

* **Coleta via link público no Google Colab:** leitura direta da planilha oficial de vendas (`vendas-festival-show-da-ilha`) via `export?format=csv`, evitando armazenar cópia duplicada da planilha bruta no repositório e garantindo rastreabilidade direta à fonte.
* **Auditoria dos dados brutos (`df_raw`):** verificação estrutural (`shape`, `head()`, `info()`, `isna().sum()`, `nunique()`, `duplicated().sum()`, `value_counts()` e `describe()`), mapeando `134` registros iniciais com `6` duplicatas exatas e inconsistências de escrita em `setor`, `faixa_horaria`, `valor_vendido` e `estoque_zerado`.

### 1.2 Regras de Transformação Aplicadas

* **Normalização de cabeçalhos e linhas vazias:** remoção de espaços extras nos nomes das colunas (`str.strip()`) e descarte de linhas integralmente vazias (`dropna(how="all")`).
* **Padronização de setores (`setor`):** unificação (sem acentos, *case-insensitive* e sem espaços duplicados) para os **4 pontos oficiais** do festival: `Bar Central`, `Bar Lagoa`, `Bar Palco Principal` e `Praça de Alimentação` (corrigindo variações como `Bar Principal`, `bar central` e `Praca de Alimentacao`).
* **Padronização de faixas horárias (`faixa_horaria`):** extração via expressão regular para o padrão único `HHh - HHh` (`16h - 18h`, `18h - 20h`, `20h - 22h` e `22h - 00h`).
* **Limpeza de moeda e status:** conversão de `valor_vendido` (de texto formatado em `R$` com vírgula decimal para `float64`), tipagem numérica (`pd.to_numeric`) para `caixas_abertos`, `qtd_vendas` e `transacoes_recusadas`, e padronização de `estoque_zerado` (`Sim` / `Não`).
* **Deduplicação e exportação:** remoção das **6 linhas duplicadas** (`134` → **`128` registros válidos**), exportação de `dados/vendas_tratada.csv` (`encoding="utf-8-sig"`, `index=False`) e atualização de `requirements.txt` e do notebook `analise.ipynb`.

### 1.3 Provas de Qualidade e Números Validados (`dados/vendas_tratada.csv`)

* **Simetria dimensional completa:** `2 dias × 4 setores × 4 faixas horárias × 4 intervalos = 128 registros` exatos (`32` por setor e `32` por faixa horária).
* **Zero nulos e zero duplicatas:** `0` células nulas e `0` linhas duplicadas após o tratamento, com domínios categóricos fechados e prontos para cruzamento (`JOIN`).
* **Faturamento total tratado:** **`R$ 225.993,47`** (reconciliado integralmente por setor e por faixa horária).

| Setor | Registros | Faturamento Total |
| :--- | :---: | :---: |
| `Bar Central` | 32 | R\$ 43.726,36 |
| `Bar Lagoa` | 32 | R\$ 39.048,40 |
| `Bar Palco Principal` | 32 | R\$ 45.763,06 |
| `Praça de Alimentação` | 32 | R\$ 97.455,65 |

| Faixa Horária | Registros | Faturamento Total |
| :--- | :---: | :---: |
| `16h - 18h` | 32 | R\$ 29.467,78 |
| `18h - 20h` | 32 | R\$ 60.887,22 |
| `20h - 22h` | 32 | R\$ 76.324,11 |
| `22h - 00h` | 32 | R\$ 59.314,36 |

### Como Executar o ETL de Vendas

1. Acesse o [Google Colab](https://colab.research.google.com/), clique na aba **GitHub**, informe `warleyroma/desafio03-festival-ilha-do-som` e abra o notebook `analise.ipynb` (ou clone o repositório localmente e instale as dependências com `pip install -r requirements.txt`).
2. Execute todas as células do notebook para puxar os dados atualizados do link público da planilha de vendas, rodar o diagnóstico preliminar, aplicar o tratamento e gerar `dados/vendas_tratada.csv`.

# 2. Análise Exploratória e Processamento da base de relatos - Elcio
## 2.1 Coleta e Padronização (dados/relatos.csv)
- *Origem dos dados:* base de relatos do festival (49 registros válidos, sem nulos e sem duplicatas), abrangendo os dias 14/11/2026 e 15/11/2026.
- *Extração de horário e faixa:* extração da hora a partir de data_hora para o padrão HHh - HHh (16h - 18h, 18h - 20h, 20h - 22h e 22h - 00h).
- *Padronização de setores e tags:* organização nos setores do festival (Bar Central, Bar Lagoa, Bar Palco Principal e Praça de Alimentação) e identificação dos *39 relatos de problema* (Fila: 14, Pagamento: 13, Estoque: 12), separando Elogio (8) e Outro (2).

## 2.2 Distribuição dos Relatos de Problema (Total: 39)

| Setor | 18h - 20h | 20h - 22h | 22h - 00h | Total |
| :--- | :---: | :---: | :---: | :---: |
| Bar Central | 4 | 3 | 5 | *12* |
| Bar Lagoa | 2 | 4 | 1 | *7* |
| Bar Palco Principal | 1 | 5 | 3 | *9* |
| Praça de Alimentação | 0 | *10* | 1 | *11* |
| *Total geral* | *7* | *22* | *10* | *39* |

## 2.3 Principais Achados
* *Maior volume no pico:* a faixa 20h - 22h concentra *22 dos 39 relatos de problema* (56,4%).
* *Ponto crítico (Praça de Alimentação, 20h - 22h):* maior concentração isolada (*10 relatos de problema, nota média **1,6), sendo 4 de Estoque, 3 de Fila e 3 de Pagamento, acompanhada por queda de *-18,53%** nas vendas em relação à faixa anterior (18h - 20h).


# 3. Cruzamento Vendas × Relatos e Ponto Crítico - Israel
## 3.1 Análise Preliminar
Seguindo o roteiro oficial do desafio e integrando-se à base tratada `dados/vendas_tratada.csv`:

1. Carregamento e conferência das bases `dados/vendas_tratada.csv` e `dados/relatos.csv`.
2. Preparação dos relatos (`data_hora` → `hora` → `faixa_horaria`, padronização de local → setor e filtro de relatos de problema: Fila, Estoque e Pagamento).
3. Agregação separada (somando 14/11 e 15/11) e cruzamento (`LEFT JOIN`) por setor e `faixa_horaria`, gerando as `16` combinações (`4 setores × 4 faixas`).
4. Cálculo da variação percentual de vendas em relação à faixa imediatamente anterior dentro do mesmo setor.
5. Aplicação do roteiro em 6 passos para identificar **ponto_critico, principal_motivo, qtd_relatos_ponto_critico e variacao_vendas**.
6. Validação operacional na base de vendas (`estoque_zerado`, `transacoes_recusadas`, `caixas_abertos`) e exportação de `dados/cruzamento.csv` para os mapas de calor e preenchimento da aba Resumo.

## 3.2 Conclusão Técnica
1. **Ponto crítico confirmado**: Praça de Alimentação, 20h - 22h.
   - Concentra o maior volume de reclamações de todo o festival (10 relatos de problema, nota média 1,6 estrelas).
   - Apresenta queda expressiva de -18,53% nas vendas (R$ 33.803,26 em 18h - 20h → R$ 27.538,66 em 20h - 22h, uma perda de R$ 6.264,60 exatamente no horário de pico do show principal).
2. **Causa raiz principal (principal_motivo = Estoque)**:
   - Entre os **10 relatos críticos**, Estoque lidera com 4 ocorrências (seguido por 3 de Fila e 3 de Pagamento).
   - A base de vendas confirma integralmente o relato do público: `estoque_zerado` = Sim em 8 de 8 intervalos (100%) entre 20h e 22h nos dois dias, agravado por 58 transações recusadas (picos de 26 às 21:00 de 14/11 e 25 às 21:00 de 15/11, derrubando a receita para R$ 788,56 e R$ 1.275,86 nesses horários) e redução de `caixas_abertos` de 6 para 4 em metade dos intervalos.

# 4. Análise Exploratória das Vendas, Mapa de Calor e Gráficos - Liedson

<img src="imagens/imagens/mapa_relatos.png" alt="banner" width="900">
<img src="imagens/imagens/mapa_vendas.png" alt="banner" width="900">


# 5. Construção da Planilha Squad - Rafael
## 5.1 Como foi feito
- A hora de cada relato foi extraída de data_hora e agrupada em quatro faixas: `16h–18h`, `18h–20h`, `20h–22h` e `22h–00h` (a mesma faixa usada em Vendas).
- Os relatos foram separados em problema (**Fila, Estoque, Pagamento**) e não problema (**Elogio, Outro**).
- A aba Cruzamento soma vendas e recusas, conta relatos e calcula a nota média e a variação de vendas em relação à faixa anterior, por setor e faixa horária.

## 5.2 Ponto crítico
- É a combinação com mais reclamações: `10` dos 39 relatos de problema, com motivos misturados (**Estoque, Pagamento e Fila**).
- É o único setor cujas vendas caem nessa faixa: de R$ 33.803 (`18h–20h`) para R$ 27.539, uma **queda de 18,5%**. Os três bares vendem mais no mesmo horário.
- O estoque ficou zerado em todos os 8 registros dessa faixa, e a praça teve 58 transações recusadas, a maior marca entre os setores.
- Isso pesa porque a praça é a maior fonte de receita: R$ 97,5 mil dos R$ 226 mil vendidos (43%).

## 5.3 Recomendações
- Reforçar o estoque, principalmente de comida na praça e de bebida, gelo e copos nos bares, antes das 20h.
- Garantir pagamento redundante (mais de um provedor, Pix e cartão em todos os caixas, plano B offline) para o pico das 20h–22h.
- Manter todos os caixas abertos nos horários de pico e separar a compra da retirada para evitar a fila dupla.
- Melhorar a sinalização dos bares e treinar os atendentes.
- Resolver rápido os casos de cobrança duplicada e de Pix não confirmado.

# 6. Automação de Relatos e Integração com a Planilha - Davi
Minha contribuição no desafio foi desenvolver a parte de *Automação e Inteligência Artificial*, conectando a coleta e o tratamento de relatos do público aos dados consolidados pela equipe. A proposta foi organizar o fluxo em etapas claras, para que os feedbacks fossem estruturados na planilha e os insights da análise pudessem ser apresentados à diretoria em um resumo executivo por e-mail.

## 6.1 Arquitetura da solução

A automação foi organizada em dois cenários no `Make.com`.

1. No *cenário de coleta de feedbacks*, o fluxo acessa a página de relatos do festival por uma requisição HTTP. O conteúdo obtido é processado para separar os campos relevantes de cada comentário, como identificador, autor, data e hora, nota, local, categoria e texto do relato. Em seguida, o Gemini analisa os comentários e atribui uma classificação, mantendo o relato original disponível para consulta. Os registros são enviados à planilha compartilhada do projeto, na aba “Relatos”, seguindo uma estrutura de colunas definida para facilitar a leitura e o cruzamento com os dados de vendas.

2. No *cenário de resumo executivo*, o Make consulta o arquivo resumo.csv publicado no repositório do GitHub pela equipe de Dados. Esse arquivo serve como fonte para o resumo: assim, a IA não precisa inferir os resultados diretamente dos dados brutos de vendas nem dos relatos individuais. O Gemini recebe o conteúdo consolidado e produz um resumo em HTML, organizado para leitura em e-mail. Por fim, o módulo Gmail está configurado para enviar a mensagem ao destinatário de teste, permitindo revisar o conteúdo antes do envio à diretoria.

## 6.2 Decisões de arquitetura

A separação em dois cenários foi escolhida para reduzir o acoplamento entre as etapas. A coleta de relatos pode ser executada e revisada sem depender do envio do resumo executivo; da mesma forma, o resumo pode ser atualizado quando a equipe de Dados publicar uma nova análise no repositório.

O prompt do Gemini foi definido para produzir uma saída padronizada em HTML e usar somente as informações recebidas. Ele orienta a IA a apresentar uma síntese, avaliar filas, falta de estoque e falhas de pagamento separadamente, destacar evidências numéricas, propor recomendações vinculadas aos dados e explicitar limitações quando não houver evidências suficientes. Essa decisão ajuda a reduzir conclusões inventadas e a manter os resumos consistentes entre execuções.

A planilha compartilhada foi usada como destino estruturado dos relatos. A aba foi configurada como “Relatos”, sem dois-pontos no nome, e as colunas foram organizadas para que o Make pudesse mapear cada campo de forma previsível. Durante a configuração, também foi necessário corrigir a forma de selecionar a planilha no Make: o identificador deve ser informado como ID da planilha, sem ser tratado como caminho do Drive.

## 6.3 Ferramentas utilizadas

- *Make.com:* orquestra os cenários, realiza as requisições HTTP, conecta os serviços e controla o fluxo entre coleta, classificação, planilha e envio de e-mail.
- *Gemini:* classifica os relatos do público e redige o resumo executivo em HTML a partir da análise consolidada.
- *Google Sheets:* armazena os relatos estruturados e permite o compartilhamento e a consulta pela equipe.
- *GitHub:* disponibiliza o arquivo `resumo.csv` produzido pela equipe de Dados para alimentar o cenário executivo.
- *Gmail:* envia o resumo executivo por e-mail. A conexão foi autorizada no Make; antes do envio final, o conteúdo do corpo precisa estar mapeado para o resultado do Gemini, identificado como *2. Result*, e ser revisado.

## Resultado e cuidados de execução

A solução conecta a coleta dos feedbacks à planilha do projeto e prepara um fluxo para transformar a análise da equipe em um e-mail executivo. Os dados de vendas tratados pela equipe foram reportados como *128 registros válidos, totalizando R$ 225.993,47*. Esses números entram no contexto do desafio, mas as causas do prejuízo — filas, falta de estoque ou falhas de pagamento — devem ser apresentadas como conclusões somente quando estiverem sustentadas pela análise consolidada.

Para evitar duplicidade, a coleta inicial deve ser executada uma única vez quando a fonte contiver os mesmos relatos fixos. O cenário executivo deve ser testado primeiro com o endereço de teste, conferindo se o conteúdo recebido contém o HTML gerado pelo Gemini, e só depois direcionado à diretoria. Assim, a automação mantém uma trilha clara entre os dados de origem, a análise da equipe e a comunicação final.




