# Presença do cinema dos EUA no Brasil, antes e depois do streaming (2009–2024)

MVP da disciplina **Sprint: Análise de Dados e Boas Práticas** — PUC-Rio.
Autor: Pedro de Carvalho Junior.

## Objetivo

Análise exploratória e pré-processamento dos dados oficiais de público de cinema no Brasil. O foco é medir quanto espaço os filmes produzidos nos Estados Unidos ocupam na oferta (títulos em cartaz) e na demanda (ingressos vendidos), e comparar quatro períodos:

| Era | Anos |
|---|---|
| Pré-streaming | 2009–2011 (a Netflix chegou ao Brasil em setembro de 2011) |
| Expansão do streaming | 2012–2019 |
| Pandemia | 2020–2021 |
| Pós-pandemia | 2022–2024 |

O trabalho é descritivo: não há treino de modelos. As perguntas (H1, H2) e as conclusões estão no notebook.

## Como executar

1. Abra o notebook no Google Colab: https://colab.research.google.com/drive/1SweloQF2UWzRWEZcQnO2pvw7pj7vbulx?usp=sharing
2. Menu *Ambiente de execução → Executar tudo*.

Não é preciso subir nenhum arquivo nem usar credenciais. O notebook lê os dados direto deste repositório pelo endereço *raw* do GitHub. As dependências (`pandas`, `numpy`, `matplotlib`) já vêm instaladas no Colab, e as versões usadas aparecem na seção 3 do notebook.

## Conteúdo do repositório

| Arquivo | Descrição |
|---|---|
| `MVP_penetracao_cultural_EUA_BR.ipynb` | Notebook do MVP: código, resultados, decisões, conclusões e checklist |
| `listagem-de-filmes-brasileiros-e-estrangeiros-exibidos-2009-a-2024.csv` | Cópia fiel, sem alterações, do arquivo publicado pela ANCINE |
| `README.md` | Este arquivo |

## Dados

- **Fonte:** Agência Nacional do Cinema (ANCINE) — Observatório Brasileiro do Cinema e do Audiovisual (OCA), *Listagem de Filmes Brasileiros e Estrangeiros Exibidos 2009 a 2024*.
- **Página:** https://www.gov.br/ancine/pt-br/oca/publicacoes-teste-ii/mercado-audiovisual-brasileiro/arquivos-cinema
- **Versão:** publicada em 04/04/2025; obtida em 17/12/2026.
- **Unidade original:** um filme exibido em um ano, com distribuidora, país(es) produtor(es), gênero, público e renda.
- **Condições de uso:** dados abertos da ANCINE. O uso é livre, com crédito da autoria e compartilhamento pela mesma licença.
- **Observações:** o arquivo traz uma linha de título, colunas vazias e notas metodológicas no rodapé. O notebook trata isso na leitura, sem alterar o arquivo. A metodologia da ANCINE mudou em 2020–2021 (ano cinematográfico, troca de sistema de coleta e de critério das distribuidoras); o notebook documenta essas mudanças.

## Estrutura do notebook

1. Problema e perguntas
2. Fonte e dicionário das variáveis
3. Ambiente e carregamento
4. Análise exploratória: diagnóstico de qualidade, estatísticas e Figuras 1–5
5. Pré-processamento e decisões D1–D4, com comparação de alternativas e verificações antes/depois
6. Respostas e conclusão
7. Checklist de entrega
8. Referências
9. Declaração de uso de IA

## Uso de IA

Uma ferramenta de IA generativa foi usada como apoio na estrutura e no código. A seção 9 do notebook descreve o uso.
