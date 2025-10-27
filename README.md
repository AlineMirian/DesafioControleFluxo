# ☕ Desafio Controle de Fluxo - Java

Sistema de contagem desenvolvido em Java que valida parâmetros e imprime números incrementados, implementando tratamento de exceções customizadas.

---

## 🎯 Sobre o Desafio

Projeto desenvolvido como parte do **Santander Bootcamp 2023 - Fullstack Java+Angular** da [Digital Innovation One](https://www.dio.me/).

O sistema recebe dois números inteiros via terminal, calcula a diferença entre eles e imprime uma contagem incremental. Se o primeiro número for maior ou igual ao segundo, uma exceção customizada é lançada.

---

## 🚀 Funcionalidades

- ✅ Leitura de dois parâmetros inteiros via terminal
- ✅ Validação de parâmetros (segundo deve ser maior que o primeiro)
- ✅ Cálculo automático de iterações (diferença entre parâmetros)
- ✅ Impressão incremental de números
- ✅ Tratamento de exceção customizada
- ✅ Mensagens de erro amigáveis

---

## 📦 Estrutura do Projeto

DesafioControleFluxo/
│
├── Contador.java # Classe principal com lógica de contagem
├── ParametrosInvalidosException.java # Exceção customizada
└── README.md # Documentação do projeto


---

## 🛠️ Tecnologias Utilizadas

- **Java 17+** (ou versão compatível)
- **Scanner** - Para entrada de dados
- **Exception Handling** - Try-Catch e Throws
- **Custom Exceptions** - Exceções personalizadas

---

## 💻 Como Executar

### Pré-requisitos

- JDK 17 ou superior instalado
- Terminal/CMD ou IDE Java (Eclipse, IntelliJ IDEA, VS Code)

### Passo 1: Clone o Repositório

git clone https://github.com/AlineMirian/DesafioControleFluxo.git
cd DesafioControleFluxo


### Passo 2: Compile o Projeto

javac ParametrosInvalidosException.java Contador.java


### Passo 3: Execute o Programa

java Contador


### Passo 4: Insira os Parâmetros

Digite o primeiro parâmetro
12
Digite o segundo parâmetro
30


---

## 📊 Exemplos de Uso

### Exemplo 1: Entrada Válida ✅

**Entrada:**
Digite o primeiro parâmetro
12
Digite o segundo parâmetro
30

**Saída:**
Imprimindo o número 1
Imprimindo o número 2
Imprimindo o número 3
...
Imprimindo o número 18


**Explicação:** 30 - 12 = 18 iterações

---

### Exemplo 2: Parâmetro Inválido ❌

**Entrada:**
Digite o primeiro parâmetro
30
Digite o segundo parâmetro
12

**Saída:**
O segundo parâmetro deve ser maior que o primeiro


**Explicação:** O primeiro parâmetro (30) é maior que o segundo (12), lançando a exceção.

---

### Exemplo 3: Parâmetros Iguais ❌

**Entrada:**
Digite o primeiro parâmetro
10
Digite o segundo parâmetro
10


**Saída:**
O segundo parâmetro deve ser maior que o primeiro


**Explicação:** Parâmetros iguais também lançam exceção.

---

## 🧩 Conceitos Aplicados

| Conceito | Descrição |
|----------|-----------|
| **Controle de Fluxo** | Uso de estruturas `if-else` e `for` |
| **Exceções** | Try-Catch para tratamento de erros |
| **Custom Exceptions** | Criação de `ParametrosInvalidosException` |
| **Scanner** | Leitura de entrada do usuário |
| **Throws** | Declaração de exceção em método |
| **Validação** | Lógica de negócio para validar parâmetros |

---

## 🧪 Testes Realizados

- [x] Teste com diferença de 18 números (12 e 30)
- [x] Teste com diferença de 9 números (1 e 10)
- [x] Teste com primeiro parâmetro maior (30 e 12)
- [x] Teste com parâmetros iguais (5 e 5)
- [x] Teste com números negativos
- [x] Validação de mensagens de erro
