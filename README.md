# Control_Systems
Repositório da disciplina **TI0118 - Introdução a Sistemas de Controle**, com os homeworks e estudos feitos em Python no Jupyter Notebook.

## Homeworks

| Homework | Descrição |
|---|---|
| [HW1 - Modelagem e transformada de Laplace](HW1/Control_HW1.ipynb) | Tanque com aquecimento, linearização, espaço de estados, transformadas direta e inversa e solução de EDO |
| [HW2 - Identificação, resposta no tempo e estabilidade](HW2/Control_HW2.ipynb) | Identificação de modelos, efeito de zeros, estabilidade, Lyapunov, Routh-Hurwitz e controle em cascata |
| [HW3 - Lugar das raízes e projeto de controladores](HW3/Control_HW3.ipynb) | Controle de nível em dois tanques, lugar das raízes, Bode e Nyquist |

O HW2 usa os dados da pasta [HW2/data](HW2/data). Os dois arquivos originais tinham o mesmo conteúdo, então os dados B foram recuperados a partir do gráfico da curva.

## Estudos

| Notebook | Descrição |
|---|---|
| [EDOs](Theoretical/EDOs.ipynb) | Solução numérica de equações diferenciais |
| [Covid](Experimental/Covid.ipynb) | Modelo SEIR da propagação da COVID-19 em um campus universitário |

## Como executar

```
pip install numpy scipy sympy matplotlib notebook
jupyter notebook
```
