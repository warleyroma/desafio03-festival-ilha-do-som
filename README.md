# Desafio 03: O Mistério do Festival Ilha do Som

Repositório da equipe para o desafio de análise de dados e automação do **Festival Ilha do Som** (dias **14/11/2026** e **15/11/2026**).

## Squad e Frentes de Trabalho

* **Warleyson** — Ciência de Dados (ETL da base de vendas, auditoria de qualidade, padronização, validação de métricas e geração de `dados/vendas_tratada.csv`)
* **Elcio, Israel, Liedson e Rafael** — Ciência de Dados (análise exploratória de negócio, processamento de relatos/feedback, cruzamento `vendas × feedback`, mapas de calor e consolidação de insights)
* **Davi** — Automação IA (fluxo de coleta/classificação de relatos e integração com a planilha do squad)

### Quadro de Responsabilidades e Status da Equipe

| Integrante | Trilha | Tarefa / Frente de Atuação | Entregável Principal | Status |
| :--- | :--- | :--- | :--- | :---: |
| **Warleyson** | Ciência de Dados | Coleta via link público, diagnóstico preliminar, limpeza, padronização e validação da base de vendas | `analise.ipynb` + `dados/vendas_tratada.csv` | ✅ Concluído |
| **Elcio** | Ciência de Dados | Análise exploratória e processamento/padronização da base de relatos (`feedback-festival-show-da-ilha`) | `dados/relatos.csv` + notebook de análise | ⏳ Em andamento |
| **Israel** | Ciência de Dados | Cruzamento `vendas × feedback` por setor e faixa horária e investigação de gargalos operacionais | Notebook de cruzamento e diagnóstico | ⏳ Em andamento |
| **Liedson** | Ciência de Dados | Construção de mapas de calor, indicadores visuais e apoio na identificação de padrões críticos | Gráficos e mapas de calor consolidados | ⏳ Em andamento |
| **Rafael** | Ciência de Dados | Consolidação executiva de insights, recomendações acionáveis e preenchimento da aba `Resumo` | Aba `Resumo` + síntese final do squad | ⏳ Em andamento |
| **Davi** | Automação IA | Estruturação do fluxo de automação para coleta/classificação de relatos e integração com a planilha | Fluxo de automação IA documentado | ⏳ Em andamento |

## Links Oficiais do Projeto

* **Repositório GitHub:** <https://github.com/warleyroma/desafio03-festival-ilha-do-som>
* **Planilha Oficial de Vendas (`vendas-festival-show-da-ilha`):** <https://docs.google.com/spreadsheets/d/1qCKG0MNJqHzhZZYSLgJ4aoCRVWQre-UNBlIL4qJ9_eU/edit>
* **Endpoint CSV Público de Vendas (usado no ETL):** `https://docs.google.com/spreadsheets/d/1qCKG0MNJqHzhZZYSLgJ4aoCRVWQre-UNBlIL4qJ9_eU/export?format=csv`
* **Planilha Oficial de Feedback e Relatos (`feedback-festival-show-da-ilha`):** <https://docs.google.com/spreadsheets/d/1b28m3e2h49k2qA8B-exemplo-feedback-squad/edit> *(substituir pelo link exato de compartilhamento da planilha de feedback do squad, caso necessário)*

## O que Já Foi Feito (Etapa de ETL e Qualidade de Vendas — Warleyson)

### 1. Coleta e Diagnóstico Preliminar

* **Coleta via link público no Google Colab:** leitura direta da planilha oficial de vendas (`vendas-festival-show-da-ilha`) via `export?format=csv`, evitando armazenar cópia duplicada da planilha bruta no repositório e garantindo rastreabilidade direta à fonte.
* **Auditoria dos dados brutos (`df_raw`):** verificação estrutural (`shape`, `head()`, `info()`, `isna().sum()`, `nunique()`, `duplicated().sum()`, `value_counts()` e `describe()`), mapeando `134` registros iniciais com `6` duplicatas exatas e inconsistências de escrita em `setor`, `faixa_horaria`, `valor_vendido` e `estoque_zerado`.

### 2. Regras de Transformação Aplicadas

* **Normalização de cabeçalhos e linhas vazias:** remoção de espaços extras nos nomes das colunas (`str.strip()`) e descarte de linhas integralmente vazias (`dropna(how="all")`).
* **Padronização de setores (`setor`):** unificação (sem acentos, *case-insensitive* e sem espaços duplicados) para os **4 pontos oficiais** do festival: `Bar Central`, `Bar Lagoa`, `Bar Palco Principal` e `Praça de Alimentação` (corrigindo variações como `Bar Principal`, `bar central` e `Praca de Alimentacao`).
* **Padronização de faixas horárias (`faixa_horaria`):** extração via expressão regular para o padrão único `HHh - HHh` (`16h - 18h`, `18h - 20h`, `20h - 22h` e `22h - 00h`).
* **Limpeza de moeda e status:** conversão de `valor_vendido` (de texto formatado em `R$` com vírgula decimal para `float64`), tipagem numérica (`pd.to_numeric`) para `caixas_abertos`, `qtd_vendas` e `transacoes_recusadas`, e padronização de `estoque_zerado` (`Sim` / `Não`).
* **Deduplicação e exportação:** remoção das **6 linhas duplicadas** (`134` → **`128` registros válidos**), exportação de `dados/vendas_tratada.csv` (`encoding="utf-8-sig"`, `index=False`) e atualização de `requirements.txt` e do notebook `analise.ipynb`.

### 3. Provas de Qualidade e Números Validados (`dados/vendas_tratada.csv`)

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

## Como Executar o ETL de Vendas

1. Acesse o [Google Colab](https://colab.research.google.com/), clique na aba **GitHub**, informe `warleyroma/desafio03-festival-ilha-do-som` e abra o notebook `analise.ipynb` (ou clone o repositório localmente e instale as dependências com `pip install -r requirements.txt`).
2. Execute todas as células do notebook para puxar os dados atualizados do link público da planilha de vendas, rodar o diagnóstico preliminar, aplicar o tratamento e gerar `dados/vendas_tratada.csv`.

## Modelo de Entrega Final do Desafio

Para manter a organização do repositório e atender aos critérios de avaliação até **16/12/2026**, a entrega do squad seguirá esta estrutura padrão:

### 1. Estrutura Esperada de Arquivos no Repositório

```text
desafio03-festival-ilha-do-som/
├── dados/
│   ├── vendas_tratada.csv        # Base de vendas limpa e validada (128 registros) [✅]
│   └── relatos.csv               # Base consolidada de feedback e tags tratadas [⏳]
├── analise.ipynb                 # Notebook principal de ETL e diagnóstico de vendas [✅]
├── requirements.txt              # Dependências Python do projeto [✅]
└── README.md                     # Documentação geral, status do squad e guia de execução [✅]
```

*(Notebooks complementares de análise exploratória, cruzamento e mapas de calor podem ser adicionados na raiz ou em uma pasta `notebooks/` com nomes identificáveis por frente/autor.)*

### 2. Componentes Obrigatórios da Entrega

* **Bases Tratadas (`dados/`):** arquivos CSV limpos, sem duplicatas, com chaves padronizadas (`setor` / `Local` e `faixa_horaria`) prontas para cruzamento.
* **Notebooks Reproduzíveis (`.ipynb`):** códigos comentados, com saídas visíveis e executáveis no Google Colab sem dependência de caminhos locais privados.
* **Planilha Consolidada (`Resumo`):** aba `Resumo` preenchida com os principais indicadores quantitativos, cruzamento `vendas × feedback`, diagnóstico dos gargalos críticos e recomendações práticas para a próxima edição do festival.
* **Automação IA:** fluxo funcional demonstrando a ingestão/classificação dos relatos dos participantes.

## Próximos Passos

1. **Alinhamento de chaves para cruzamento:** utilizar `setor` (`Local`) e `faixa_horaria` (consolidando `14/11/2026` e `15/11/2026`) como chaves principais entre `dados/vendas_tratada.csv` e a base tratada de relatos (`dados/relatos.csv`).
2. **Processamento dos relatos e tags:** extrair, limpar e consolidar os registros da planilha `feedback-festival-show-da-ilha` (`Autor`, `Data_Hora`, `Estrelas`, `Local`, `Tag`, `Comentario`) gerando `dados/relatos.csv`.
3. **Cruzamento e análise de gargalos (`vendas × feedback`):** correlacionar quedas de faturamento, `transacoes_recusadas`, `estoque_zerado` e `caixas_abertos` com as reclamações por setor e horário (com atenção especial à `Praça de Alimentação` a partir das `20h`).
4. **Entregáveis finais e fechamento (prazo: 16/12/2026):** produzir mapas de calor/visualizações consolidadas, preencher a aba `Resumo` da entrega do squad e validar todos os arquivos no repositório GitHub.

## Guia Rápido de Git e GitHub para Iniciantes (Passo a Passo)

Se você nunca usou Git ou GitHub antes, siga este passo a passo simples para baixar o projeto no seu computador e enviar suas alterações sem risco de perder trabalho.

### Passo 1: Preparação Inicial (só precisa fazer uma vez)

1. **Crie uma conta no GitHub** (se ainda não tiver) em [github.com](https://github.com) e peça ao responsável do repositório para adicionar seu usuário como **Collaborator** (em *Settings > Collaborators*).
2. **Instale o Git no seu computador:** baixe em [git-scm.com/downloads](https://git-scm.com/downloads) e instale clicando em *Next* até concluir.
3. **Configure seu nome e e-mail no terminal** (abra o **Git Bash** no Windows ou o **Terminal** no Mac/Linux) e digite:

   ```bash
   git config --global user.name "Seu Nome"
   git config --global user.email "seu-email-cadastrado-no-github@exemplo.com"
   ```

### Passo 2: Como Clonar (Baixar) o Repositório pela Primeira Vez

Clonar significa criar uma cópia completa do projeto do GitHub dentro do seu computador:

1. Abra o **Git Bash** (ou Terminal) e vá até a pasta onde você quer salvar o projeto (por exemplo, `Documentos` ou `Desktop`):

   ```bash
   cd Desktop
   ```

2. Baixe o repositório usando o comando `git clone`:

   ```bash
   git clone https://github.com/warleyroma/desafio03-festival-ilha-do-som.git
   ```

3. Entre na pasta do projeto que acabou de ser criada:

   ```bash
   cd desafio03-festival-ilha-do-som
   ```

4. Pronto! Agora você já tem todos os arquivos do squad (`README.md`, `analise.ipynb`, `requirements.txt` e `dados/vendas_tratada.csv`) no seu computador.

### Passo 3: Antes de Começar a Trabalhar (Sempre Atualize Primeiro!)

Toda vez que você for abrir o projeto em um novo dia para trabalhar, baixe as novidades que os outros colegas enviaram para evitar conflitos:

```bash
git pull origin main
```

### Passo 4: Como Salvar e Enviar Suas Alterações para o GitHub

Depois de criar ou editar seus arquivos (por exemplo, seu notebook de análise ou `dados/relatos.csv`), siga esta sequência de **3 comandos** dentro da pasta `desafio03-festival-ilha-do-som`:

1. **Conferir o que foi alterado ou criado:**

   ```bash
   git status
   ```

   *(Os arquivos novos ou modificados aparecerão em vermelho.)*

2. **Adicionar os arquivos que você quer enviar:**

   ```bash
   git add .
   ```

   *(Ou adicione um arquivo específico, ex.: `git add dados/relatos.csv`)*

3. **Criar um "ponto de salvamento" (commit) explicando o que você fez:**

   ```bash
   git commit -m "feat: adiciona processamento de relatos e cruzamento inicial"
   ```

4. **Enviar para o GitHub (push):**

   ```bash
   git push origin main
   ```

   *(Na primeira vez, o Git abrirá uma janela do navegador pedindo para você fazer login no GitHub e autorizar o envio.)*

### Alternativa Sem Terminal (Direto pelo Navegador ou Google Colab)

* **Se você usa apenas o Google Colab:** abra o notebook no Colab, execute suas análises, baixe os arquivos gerados (**Arquivos > Fazer download**) e suba na página do repositório no GitHub clicando em **Add file > Upload files**.
* **Dica de ouro:** evite editar exatamente o mesmo arquivo ao mesmo tempo que outro colega; prefira criar seu próprio notebook (ex.: `analise_relatos_elcio.ipynb`, `cruzamento_rafael.ipynb`) dentro do repositório para nunca haver conflito de código.