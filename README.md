# 🎶 Desafio 03: O Mistério do Festival Ilha do Som

Análise de dados e automação integrada para identificar a causa raiz do prejuízo operacional de cerca de **25%** nos bares e na praça de alimentação do **Festival Ilha do Som** (São Luís – MA), cruzando o histórico de vendas por faixa horária e setor com os relatos coletados do público nos dois dias de evento (**14/11 e 15/11**).

---

## 1. Squad

| Integrante | Trilha | Responsabilidade Principal |
| :--- | :--- | :--- |
| **Warleyson** | Ciência de Dados | Cópia e compartilhamento da planilha do squad, contrato de dados, limpeza/padronização de vendas (`vendas_tratada.csv`), conferência com `LEIA-ME` e integração final |
| **Elcio** | Ciência de Dados | Relatos de teste (10–20 exemplos), extração de `faixa_horaria`, filtro de problemas nos 4 pontos de venda e geração de `relatos.csv` |
| **Israel** | Ciência de Dados | Cruzamento de vendas e relatos por local e faixa horária, cálculo de variação percentual em relação à faixa anterior e definição do ponto crítico |
| **Liedson** | Ciência de Dados | Mapas de calor (`mapa_vendas.png` e `mapa_relatos.png`) e análises/gráficos bônus |
| **Rafael** | Ciência de Dados | Estrutura do repositório no GitHub, `README.md`, organização das pastas (`dados/`, `analise/`, `imagens/`) e verificação de acesso público |
| **Davi** | Automação IA | Coleta e classificação dos relatos do site via Make + IA na aba `Relatos` e disparo do e-mail para o Diretor do Festival a partir da aba `Resumo` (`A1:E2`) |

---

## 2. Ferramenta Usada

* **Ferramenta principal de análise:** `[Preencher: Python (Pandas, Matplotlib, Seaborn) ou Google Sheets]`
* **Automação & Classificação:** Make + IA integrada à planilha oficial do squad

---

## 3. Link da Planilha do Squad

* **Planilha do Squad (cópia modelo):** `[Inserir link aqui — permissão: Qualquer pessoa com o link: Leitor]`

---

## 4. Como Fizemos

1. **Contrato de Dados e Preparação da Planilha:** Criamos a planilha compartilhada do squad com as abas `Relatos`, `Vendas`, `Cruzamento` e `Resumo`, alinhando os formatos de entrada (aba `Relatos`) e saída (`A1:E2` na aba `Resumo`) com a trilha de Automação.
2. **Tratamento das Vendas:** Padronizamos os nomes dos setores de venda (`Bar Central`, `Bar Lagoa`, `Bar Palco Principal` e `Praça de Alimentação`) e das faixas horárias, convertemos os valores monetários em texto (`"R$ 710,78"`) para formato numérico, removemos duplicatas e validamos os totais com os números de conferência da aba `LEIA-ME` (`dados/vendas_tratada.csv`).
3. **Preparação dos Relatos:** Extraímos `faixa_horaria` a partir de `data_hora` (`dd/mm/aaaa às hh:mm`), validamos os dados com relatos fictícios de teste durante a construção do fluxo e, com os dados oficiais (`dados/relatos.csv`), filtramos os relatos de problema (`Fila`, `Estoque` e `Pagamento`) nos 4 pontos de venda.
4. **Cruzamento, Variação e Mapas de Calor:** Consolidamos vendas e relatos (somando **14/11** e **15/11**) por local e faixa horária na aba `Cruzamento`, calculamos a variação percentual de vendas em relação à faixa anterior do mesmo local e geramos os mapas de calor com locais nas linhas e faixas horárias nas colunas para identificar o ponto crítico com queda de vendas.

---

## 5. Mapas de Calor

![Mapa de vendas](imagens/mapa_vendas.png)

![Mapa de relatos](imagens/mapa_relatos.png)

---

## 6. Respostas às 3 Perguntas

1. **Em qual horário e setor houve mais reclamação?**
   * **Resposta:** `[Preencher local e faixa horária — ex.: XXXXX, entre XXh e XXh]` com `[X]` reclamações registradas.
2. **Qual foi o principal motivo das reclamações em cada local?**
   * **Bar Central:** `[Preencher tag principal e contagem — ex.: Fila (X)]`
   * **Bar Lagoa:** `[Preencher tag principal e contagem — ex.: Estoque (X)]`
   * **Bar Palco Principal:** `[Preencher tag principal e contagem — ex.: Pagamento (X)]`
   * **Praça de Alimentação:** `[Preencher tag principal e contagem — ex.: Fila (X)]`
3. **Onde e quando as reclamações coincidem com a queda nas vendas, ou seja, que problema mais fez o festival perder dinheiro?**
   * **Resposta:** `[Preencher ponto crítico, motivo principal, quantidade de relatos de problema e variação percentual — ex.: Local X, XXh - XXh, com foco em Tag, Y relatos de problema e variação de -Z% frente à faixa anterior]`.

---

## 7. Resumo (Contrato de Saída — Aba `Resumo` / Células `A1:E2`)

| `ponto_critico` | `principal_motivo` | `qtd_relatos_ponto_critico` | `variacao_vendas` | `recomendacoes` |
| :--- | :--- | :--- | :--- | :--- |
| `[Local, HHh - HHh]` | `[Fila / Estoque / Pagamento]` | `[Número]` | `[-XX% ou "sem faixa anterior"]` | `1) ... 2) ... 3) ...` |

---

## 8. Recomendações para a Diretoria

1. `[Recomendação 1 — ação operacional focada no ponto crítico e no motivo principal, citando setor e horário]`
2. `[Recomendação 2 — ação preventiva para picos de demanda, estoque, filas ou meios de pagamento]`
3. `[Recomendação 3 — medida de monitoramento em tempo real para os próximos eventos do festival]`