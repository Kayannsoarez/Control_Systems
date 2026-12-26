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
| [08 - Liga-desliga e PID](Fundamentals/08_OnOff_PID.ipynb) | Histerese, efeito dos termos P, I e D, ruído, saturação e anti-windup |

### Applications

| Notebook | Descrição |
|---|---|
| [01 - Covid](Applications/01_Covid.ipynb) | Modelo SEIR da propagação da COVID-19 em um campus universitário |
| [02 - Cruise Control](Applications/02_Cruise_Control.ipynb) | Controle de velocidade de um carro com PI, subidas, descidas e limite do acelerador |

## Como executar

```
pip install numpy scipy sympy matplotlib notebook
jupyter notebook
```
