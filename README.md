# Calculadora Flutter

Um aplicativo de calculadora clássica desenvolvido em Flutter, feito para oferecer uma interface limpa, responsiva e com as funções essenciais de cálculo. 

O projeto tem grande foco em organização de código, separando a lógica matemática (Modelo) das regras de interface (Componentes).

<p align="center">
  <!-- Substitua a imagem abaixo por um screenshot da sua calculadora -->
  <img src="assets/img/Screenshot_1775739205.png" alt="Screenshot da Calculadora" width="250"/>
</p>

## ✨ Funcionalidades

* **Operações Básicas**: Adição (`+`), subtração (`-`), multiplicação (`x`) e divisão (`/`).
* **Operação de Porcentagem**: Cálculo rápido de porcentagens (`%`).
* **Lógica Encadeada**: Permite cálculos contínuos (ex: `1 + 2 + 5 = 8`).
* **Limpeza de Memória**: Botão (`AC`) para resetar completamente o estado da calculadora.
* **Auto Size Text**: O visor ajusta automaticamente o tamanho da fonte para acomodar números extensos graças ao pacote `auto_size_text`.
* **Trava de Orientação**: A interface mantém o layout em pé (Portrait), garantindo a melhor visualização em telas mobile.

## 🛠️ Tecnologias Utilizadas

* **[Flutter](https://flutter.dev/)**: Framework UI versátil para a aplicação.
* **[Dart](https://dart.dev/)**: Linguagem de programação.
* **[auto_size_text ^3.0.0](https://pub.dev/packages/auto_size_text)**: Pacote para lidar com strings longas no display.

## 🗂️ Estrutura do Projeto

O código do projeto foi cuidadosamente modularizado:

```text
lib/
├── components/          # Componentes visuais isolados
│   ├── display.dart     # Visor da calculadora onde são mostrados os números
│   ├── keyboard.dart    # Teclado com montagem de todos os botões
├── models/              # Regras de negócio / Lógica
│   └── memory.dart      # Responsável pelo processamento e estado de memória
├── screens/             # Telas da aplicação
│   └── calculator.dart  # Container principal da calculadora
└── main.dart            # Ponto de entrada do Flutter
```

## 🚀 Como Executar

Siga os passos abaixo para testar o aplicativo no seu ambiente:

1. Certifique-se de que o [Flutter](https://docs.flutter.dev/get-started/install) está instalado e configurado na sua máquina.
2. Clone este repositório:
   ```bash
   git clone https://github.com/SEU_USUARIO/calculadora.git
   ```
3. Acesse a pasta do projeto:
   ```bash
   cd calculadora
   ```
4. Baixe as dependências do projeto:
   ```bash
   flutter pub get
   ```
5. Execute em um emulador ou dispositivo físico:
   ```bash
   flutter run
   ```