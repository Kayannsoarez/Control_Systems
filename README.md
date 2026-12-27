# Control_Systems
Repositório da disciplina **TI0118 - Introdução aos Sistemas de Controle**, com os homeworks e estudos feitos em Python no Jupyter Notebook.

## Homeworks

| Homework | Descrição |
|---|---|
| [HW1 - Modelagem e transformada de Laplace](HW1/Control_HW1.ipynb) | Tanque com aquecimento, linearização, espaço de estados, transformadas direta e inversa e solução de EDO |
| [HW2 - Identificação, resposta no tempo e estabilidade](HW2/Control_HW2.ipynb) | Identificação de modelos, efeito de zeros, estabilidade, Lyapunov, Routh-Hurwitz e controle em cascata |
| [HW3 - Lugar das raízes e projeto de controladores](HW3/Control_HW3.ipynb) | Controle de nível em dois tanques, lugar das raízes, Bode e Nyquist |

O HW2 usa os dados da pasta [HW2/data](HW2/data). Os dois arquivos originais tinham o mesmo conteúdo, então os dados B foram recuperados a partir do gráfico da curva.

## Estudos

Os estudos ficam em duas pastas:

* **Fundamentals** mostra os conceitos da disciplina com sistemas genéricos.
* **Applications** resolve problemas de sistemas reais, em simulação.

### Fundamentals

| Notebook | Descrição |
|---|---|
| [01 - EDOs](Fundamentals/01_EDOs.ipynb) | Solução numérica de equações diferenciais |
| [02 - Linearização e espaço de estados](Fundamentals/02_Linearizacao_Espaco_Estados.ipynb) | Série de Taylor, jacobianas, matrizes A, B, C e D e faixa de validade do modelo linear |
| [03 - Função de transferência e blocos](Fundamentals/03_Funcao_Transferencia_Blocos.ipynb) | Laplace, frações parciais, polos e zeros, álgebra de blocos e malha fechada |
| [04 - Sistemas de 1ª e 2ª ordem](Fundamentals/04_Primeira_Segunda_Ordem.ipynb) | Resposta ao degrau, identificação pelo gráfico, polos dominantes e efeito dos zeros |
| [05 - Erro em regime e especificações](Fundamentals/05_Erro_Regime_Especificacoes.ipynb) | Tipo do sistema, constantes de erro e região de projeto no plano s |
| [06 - Routh e lugar das raízes](Fundamentals/06_Routh_Lugar_Raizes.ipynb) | Estabilidade, tabela de Routh, faixa de ganho e construção do lugar das raízes |
| [07 - Nyquist, Bode e tempo morto](Fundamentals/07_Nyquist_Bode_Tempo_Morto.ipynb) | Margens de ganho e de fase, critério de Nyquist, atraso e aproximação de Padé |
| [08 - Liga-desliga e PID](Fundamentals/08_OnOff_PID.ipynb) | Histerese, efeito dos termos P, I e D, ruído, saturação e anti-windup |
| [09 - Sintonia de PID](Fundamentals/09_Sintonia_PID.ipynb) | Modelo a partir de ensaio, IMC, ITAE, Ziegler-Nichols, margem de fase e robustez |
| [10 - Compensadores, feedforward e cascata](Fundamentals/10_Compensadores_Feedforward_Cascata.ipynb) | Avanço e atraso de fase, correção de perturbação medida e malha em cascata |

### Applications

| Notebook | Descrição |
|---|---|
| [01 - Covid](Applications/01_Covid.ipynb) | Modelo SEIR da propagação da COVID-19 em um campus universitário |
| [02 - Cruise Control](Applications/02_Cruise_Control.ipynb) | Controle de velocidade de um carro com PI, subidas, descidas e limite do acelerador |
| [03 - Suspensão ativa](Applications/03_Suspensao_Ativa.ipynb) | Conforto e contato com o chão em um quarto de carro, com amortecimento ativo e nivelamento |
| [04 - Dois tanques](Applications/04_Dois_Tanques.ipynb) | Controle do nível do tanque inferior com PI e PID, sem transbordar o superior |
| [05 - Conversor boost](Applications/05_Conversor_Boost.ipynb) | Controle de tensão com zero no semiplano direito, degrau de carga e limite do duty |
| [06 - Recozimento de wafer](Applications/06_Recozimento_Wafer.ipynb) | Aquecimento com radiação, ganho programado e erro do pirômetro |
| [07 - Servo](Applications/07_Servo.ipynb) | Motor CC em velocidade e em posição, ganho limite por Routh, margens e saturação |
| [08 - Aeropêndulo](Applications/08_Aeropendulo.ipynb) | Braço com hélice, linearização em vários ângulos e ganho programado |
| [09 - Levitação](Applications/09_Levitacao.ipynb) | Altura de uma bola sustentada por ar, com P, PD e PID |
| [10 - Pêndulo invertido](Applications/10_Pendulo_Invertido.ipynb) | Estabilização da haste, limite de força e maior ângulo recuperável |

## Como executar

```
pip install numpy scipy sympy matplotlib notebook
jupyter notebook
```
