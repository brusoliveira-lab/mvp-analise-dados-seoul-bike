# MVP — Aluguéis de bicicletas em Seul

**Autor:** Bruno de Sousa Oliveira  
**Disciplina:** Análise de Dados e Boas Práticas — PUC-Rio

[Abrir notebook no Google Colab](https://colab.research.google.com/drive/1BoOBYEmLnFaYFQ8YeamWl0thttxemXNR?usp=sharing)

## Objetivo

Analisei em quais horários as bicicletas são mais alugadas em Seul.
Comparei os dias de semana com os fins de semana e verifiquei como
o uso varia entre horas com e sem chuva.

## Base de dados

Usei a base pública Seoul Bike Sharing Demand, da UCI, com registros
horários de dezembro de 2017 a novembro de 2018. Nas comparações de uso,
considerei apenas as horas em que o serviço estava funcionando.

- [Fonte original — UCI](https://archive.ics.uci.edu/dataset/560/seoul+bike+sharing+demand)
- [Base de dados utilizada](SeoulBikeData.csv)
- Licença: CC BY 4.0
- Registros originais: 8.760
- Registros em operação: 8.465

## Como executar

1. Abra o notebook pelo link do Google Colab.
2. Selecione Ambiente de execução > Executar tudo.
3. Aguarde a execução de todas as células.

O código carrega automaticamente o CSV deste repositório
e verifica a integridade do arquivo antes da leitura.

Não é necessário carregar arquivos manualmente.

## Tecnologias utilizadas

- Python
- Pandas
- Matplotlib
- Google Colab

As versões das bibliotecas estão registradas na seção 3 do notebook.

## Principais resultados

- Às 8h, a média foi de 1.354 aluguéis de segunda a sexta sem feriado,
  436 nos feriados que caíram nesses dias e 421 nos fins de semana.
- Ao comparar a mesma hora e estação do ano, a média de aluguéis
  foi menor com chuva em todos os 79 grupos comparáveis.

## Arquivos do projeto

| Arquivo | Descrição |
|---|---|
| [MVP3_Seoul_Bike_Sharing.ipynb](MVP3_Seoul_Bike_Sharing.ipynb) | Notebook com análises e resultados |
| [SeoulBikeData.csv](SeoulBikeData.csv) | Base de dados original |
| README.md | Documentação do projeto |
