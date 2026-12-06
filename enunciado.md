# Sensores com Defeito

**Limite de execução:** 10 minutos (CPU)

Uma rede de estações meteorológicas registra, de hora em hora, a temperatura do ar, a umidade relativa e a pressão atmosférica. A equipe responsável pela manutenção constatou que alguns sensores passaram a registrar valores incorretos. Como o volume de medições torna inviável a inspeção manual, a equipe solicitou um programa capaz de identificar as medições incorretas.

## Tarefa

São fornecidos dados reais de 20 estações de uma mesma região, nos quais foram inseridos defeitos artificiais. Para cada estação, instante e variável do conjunto de teste, determine se a medição é defeituosa (1) ou normal (0).

Os defeitos podem se manifestar de diferentes formas, como valores anômalos de curta duração, leituras travadas ou desvios graduais. Alguns deles não podem ser identificados a partir de um único sensor.

## Dados

| Arquivo | Descrição |
|---|---|
| `treino.csv` | Cerca de 6 meses de medições, sem defeitos inseridos |
| `dev.csv` | 2 meses de medições, com defeitos |
| `dev_gabarito.csv` | Respostas corretas de `dev.csv`, para avaliação local |
| `teste.csv` | 4 meses de medições, com defeitos e sem respostas |

Os arquivos de medições possuem as seguintes colunas:

| Coluna | Descrição |
|---|---|
| `estacao` | Identificador da estação, de 0 a 19 |
| `t` | Horas decorridas desde o início da série (`t % 24` corresponde à hora do dia, em UTC) |
| `temperatura` | Temperatura do ar (°C) |
| `umidade` | Umidade relativa (%) |
| `pressao` | Pressão atmosférica na estação (hPa) |

Campos vazios representam medições ausentes e nunca são considerados defeitos. Por se tratar de dados reais, o conjunto de treino pode conter ruídos e irregularidades originais.

## Saída

A solução deve ser um notebook que gere o arquivo `submissao.csv`, contendo uma linha para cada linha de `teste.csv`, na mesma ordem. Exemplo de formato:

```
estacao,t,falha_temperatura,falha_umidade,falha_pressao
0,5856,0,0,0
0,5857,0,1,0
```

## Avaliação

A pontuação é o F1-score da classe "defeito", calculado sobre todas as medições (cada variável de cada linha):

F1 = 2·VP / (2·VP + FP + FN)

em que VP é o número de verdadeiros positivos, FP o de falsos positivos e FN o de falsos negativos. A classificação final utiliza as respostas do conjunto de teste, que não são divulgadas.

A solução baseline obtém F1 = 0,175 em `dev` e 0,114 no teste.

## Restrições

- Não é permitido o acesso à internet.
- Não é permitido o uso de dados externos.
