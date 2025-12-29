# SAW Max Normalization “Apaga o Fogo”

Este script em Python simula a alocação de brigadas de combate a incêndios florestais usando o método de Normalização Máxima do Simple Additive Weighting (SAW). Ele constrói um grafo de distâncias, calcula alocações diárias com base em um índice de prioridade e gera relatórios detalhados.

---

## Tabela de Conteúdos

- [Funcionalidades](#funcionalidades)  
- [Requisitos](#requisitos)  
- [Instalação](#instalação)  
- [Uso](#uso)  
- [Formato do Arquivo de Entrada](#formato-do-arquivo-de-entrada)  
- [Arquivos de Saída](#arquivos-de-saída)  
- [Estrutura do Código](#estrutura-do-código)

---

## Funcionalidades

- **Construção de grafo** a partir de matriz de distâncias  
- **Algoritmo de Dijkstra** para cálculo de caminhos mínimos  
- **Cálculo SAW** de prioridade combinando tamanho do fogo, taxa de crescimento, capacidade das brigadas e distância  
- **Simulação diária** de alocação de brigadas e evolução/extinção de focos  
- **Exportação CSV** do cronograma de alocação (`alocacao_diaria.csv`)  
- **Exportação JSON** de dias de extinção, tempo total e focos não extintos (`resultados.json`)  
- **Plotagem opcional** do grafo usando NetworkX + Matplotlib  

---

## Requisitos

- Python 3.7 ou superior  
- [numpy](https://pypi.org/project/numpy/)  
- [networkx](https://pypi.org/project/networkx/)  
- [matplotlib](https://pypi.org/project/matplotlib/)  

---

## Instalação

```bash
pip install numpy networkx matplotlib
````

---

## Uso

```bash
python main.py <arquivo_de_instância.in>
```

Exemplo:

```bash
python main.py instancia_10.in --plot
```

- O script irá ler o arquivo `.in`, executar a simulação e gerar:

  - `alocacao_diaria.csv`
  - `resultados.json`
- Se a flag `--plot` for adicionada, uma janela Matplotlib exibirá o grafo de nós e arestas ponderadas e uma imagem do grafo `grafo.png` será criada.

---

## Formato do Arquivo de Entrada

O arquivo deve ser texto simples e seguir esta estrutura:

1. **Linha 1**: dois inteiros, `<num_focos> <num_postos>`
2. **Linha 2**: `num_postos` valores float (capacidades das brigadas em km²/h), separados por espaço
3. **Linha 3**: `num_focos` valores float (áreas iniciais dos focos), separados por espaço
4. **Linha 4**: `num_focos` valores float (fatores de crescimento diário, α), separados por espaço
5. **Seguintes** `num_focos + num_postos` linhas: cada uma é uma linha da matriz de distâncias (quadrada), em horas

Exemplo:

``` js
3 2
0.5 1.0
10.0 8.0 5.0
1.1 1.2 1.05
0.0 2.5 3.0 1.0 4.0
2.5 0.0 1.5 3.0 2.0
3.0 1.5 0.0 2.5 1.0
1.0 3.0 2.5 0.0 3.5
4.0 2.0 1.0 3.5 0.0
```

---

## Arquivos de Saída

### alocacao\_diaria.csv

Arquivo CSV com as colunas:

| dia | posto | foco | tempo\_desloc | tempo\_acao | trabalho |
| --- | ----- | ---- | ------------- | ----------- | -------- |
| 1   | b1    | f2   | 2.5           | 4.0         | 2.0      |
| …   | …     | …    | …             | …           | …        |

- **dia**: dia da simulação
- **posto**: identificador da brigada (`b1`, `b2`, …)
- **foco**: identificador do foco (`f1`, `f2`, …)
- **tempo\_desloc**: tempo de deslocamento (horas)
- **tempo\_acao**: tempo de combate (horas)
- **trabalho**: área extinta (km²)

### resultados.json

Objeto JSON resumindo:

```json
{
  "f1": { "dia_extincao": 5 },
  "f2": { "dia_extincao": 6 },
  "tempo_total": 6,
  "nao_extintos": ["f3"]
}
```

- **dia\_extincao**: dia em que cada foco foi extinto
- **tempo\_total**: último dia de extinção (se todos foram apagados)
- **nao\_extintos**: lista de focos ainda ativos após o número máximo de dias

---

## Estrutura do Código

- Classes **`Posto`** e **`Foco`** modelam brigadas e focos de incêndio
- Função **`parse_input(path)`**: lê o arquivo `.in` e retorna grafo, lista de `Posto` e lista de `Foco`
- Função **`dijkstra(graph, origem)`**: calcula caminhos mínimos a partir de um nó
- Função **`calcular_prioridade(...)`**: retorna o índice SAW para par (foco, posto)
- Função **`simular(graph, postos, focos)`**: executa o loop diário de simulação
- **Bloco principal**:

  1. Lê `sys.argv[1:]`
  2. Chama `parse_input`
  3. Executa `simular`
  4. Grava `alocacao_diaria.csv` e `resultados.json`
  5. Exibe grafo se flag `--plot` for passada (e salva a imagem em `grafo.png`)
