# Perceptron — Pocket PLA

Atividade individual da disciplina de Aprendizado de Máquina (UFPE).

## Descrição

Implementação do algoritmo **Pocket PLA** com estratégia **One-vs-Rest** para classificação dos dígitos 0–9 a partir de um conjunto de dados com 2 features.

## Algoritmo

- **Pocket PLA** — variante do Perceptron Learning Algorithm que guarda os melhores pesos encontrados durante o treinamento, sendo aplicável mesmo quando os dados não são linearmente separáveis.
- **One-vs-Rest** — estratégia multi-classe que treina um classificador binário por dígito e atribui a classe com maior score na predição.

## Resultados

| Métrica | Valor |
|---|---|
| Erro dentro da amostra (Ein) | ~0.628 |
| Erro fora da amostra (Eout) | ~0.644 |

## Fronteira de decisão

![Fronteira de decisão](fronteira_decisao.png)

## Como executar

1. Instale as dependências:
```bash
pip install numpy matplotlib
```

2. Certifique-se de que os arquivos `digits.train` e `digits.test` estão na mesma pasta do notebook.

3. Abra e execute o notebook `perceptron_pocket_pla.ipynb`.

## Arquivos

| Arquivo | Descrição |
|---|---|
| `perceptron_pocket_pla.ipynb` | Notebook com implementação completa |
| `digits.train` | Conjunto de treinamento |
| `digits.test` | Conjunto de teste |
