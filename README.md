# Trabalho Final de IA — Sistema Inteligente de Triagem em Pronto-Socorro

Projeto da disciplina de Inteligência Artificial Aplicada.

## Objetivo

Construir um sistema inteligente de triagem hospitalar com dois módulos integrados:

1. Rede Bayesiana para estimar a probabilidade de gravidade de cada paciente.
2. Algoritmos de atendimento para ordenar a fila, comparando FIFO, Gulosa e A*.

## Como executar

1. Clone ou baixe o repositório.
2. Abra a pasta no VSCode.
3. Crie e ative um ambiente virtual, se desejar.
4. Instale as dependências:

```bash
pip install -r requirements.txt
```

5. Abra o arquivo `Trabalho_Final_IA_limpo.ipynb`.
6. Selecione o kernel Python correto.
7. Execute as células de cima para baixo.

## Bibliotecas usadas

- pgmpy
- numpy
- pandas
- matplotlib
- networkx

## Observação importante

As CPTs da rede bayesiana foram definidas com valores plausíveis simulados. Isso deve ser informado no relatório.

No cenário pequeno, o notebook usa A* exato. No cenário médio, o notebook usa uma adaptação por janela para reduzir a explosão combinatória do A* em filas com 20 pacientes.
