# ALU-de-8-bits

## Sobre o Projeto
Este repositório contém a implementação de uma **Unidade Lógica e Aritmética (ALU) de 8 bits**, desenvolvida utilizando o simulador de circuitos digitais **Digital**. 

O objetivo do projeto foi projetar circuitos do zero para realizar operações matemáticas e lógicas, gerenciar barramentos de dados, implementar uma unidade de controle (via Multiplexador) e integrar registradores de estado, como o **Acumulador (AC)** e o **Registrador MQ** (usado para Quociente e Multiplicação).

##  Vídeo de Apresentação
Neste vídeo, apresento o funcionamento da ALU na prática e uma demonstração dos circuitos internos.
Parte 1:[https://youtu.be/XfSYqbVkIkI]
Parte 2: [https://youtu.be/7_d3kCyxMYg]

## Arquitetura e Operações

A ALU processa os dados recebendo dois operandos: o valor atual do registrador Acumulador (`AC`) e o operando de entrada (`N`). A seleção da operação que será gravada na saída é feita por um **Multiplexador de 8 entradas**, controlado por um seletor de 3 bits (Opcode).

| Opcode | Operação | Saída Esperada |
| :---: | :--- | :--- |
| **000** | Soma | `AC` recebe `AC + N` |
| **001** | Subtração | `AC` recebe `AC - N` (Complemento de 2) |
| **010** | Multiplicação | `AC` (8 LSB) e `MQ` (8 MSB) |
| **011** | Divisão | `AC` (Resto) e `MQ` (Quociente) |
| **100** | Shift Lógico | `AC` recebe deslocamento |
| **101** | Lógica NAND | `AC` recebe `AC NAND N` |
| **110** | Lógica XOR | `AC` recebe `AC XOR N` |

<div align="center">
  <img src="./assets/ALU.png" alt="ALU final" width="700">
  <p>ALU de 8 bits final</p>
</div>

##  Como os Módulos Foram Construídos

A arquitetura foi dividida em subcircuitos (módulos), que são os seguintes:

### 1. Soma e Subtração
A soma foi feita com um conjunto de 8 full adders de 1 bit. Para a subtração, foi implementado o conceito de **Complemento de 2**, invertendo os bits do operando, através de uma porta NOT, e somando 1, o que permite o processamento de números negativos e a extração do bit de sinal.
<div align="center">
  <img src="./assets/full-adder-1bit.png" alt="Soma completa de 1 bit" width="700">
  <p>Soma completa de 1 bit</p>
</div>
<div align="center">
  <img src="./assets/full-adder-8bit.png" alt="Soma completa de 8 bits" width="700">
  <p>Soma completa de 8 bits</p>
</div>
<div align="center">
  <img src="./assets/full-sub-8bit.png" alt="Subtração de 8 bits" width="700">
  <p>Subtração de 8 bits</p>
</div>




### 2. Multiplicação e Divisão
* **Multiplicação:** O produto de dois operandos de 8 bits gera uma saída de 16 bits. Utilizei divisores de barramento (*Splitters*) para enviar os 8 bits menos significativos (LSB) para o `AC` e os 8 bits mais significativos (MSB) para o `MQ`, além de half e full adders para as somas da multiplicação em binário
* **Divisão:** Semelhante à multiplicação, o resultado é dividido. O Quociente é direcionado ao registrador `MQ`, enquanto o Resto atualiza o `AC`.
<div align="center">
  <img src="./assets/mult_8bit.png" alt="multiplicação de 8 bits" width="700">
  <p>Multiplicação de 8 bits</p>
</div>
<div align="center">
  <img src="./assets/div_8bits.png" alt="divisão de 8 bits" width="700">
  <p>Divisão de 8 bits</p>
</div>


### 3. Operações Lógicas e Shift
As portas **NAND** e **XOR** foram aplicadas diretamente aos barramentos de 8 bits. Enquanto o shift Lógico tanto o direito quanto o esquerdo foi utilizando através de um splitter que foi possível sua construção, antes estava fazendo sem splitter o que estava causando erros
<div align="center">
  <img src="./assets/NAND.png" alt="NAND" width="700">
  <p>NAND de 8 bits</p>
</div>
<div align="center">
  <img src="./assets/XOR.png" alt="XOR" width="700">
  <p>XOR de 8 bits</p>
</div>
<div align="center">
  <img src="./assets/LSHIFT.png" alt="Shift Left" width="700">
  <p>Shift Left</p>
</div>
<div align="center">
  <img src="./assets/RSHIFT.png" alt="Shift Right" width="700">
  <p>Shift Right</p>
</div>