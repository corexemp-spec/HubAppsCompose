# HubAppsCompose

Projeto Android desenvolvido em Kotlin com Jetpack Compose. Consiste em uma Tela
Inicial (Menu) que controla a navegação entre três miniaplicativos usando apenas
controle de estado, sem XML de navegação e sem bibliotecas externas.

## Miniaplicativos

1. **Contador de Cliques** — incrementa um número a cada clique no botão.
2. **Conversor de Temperatura** — converte um valor digitado em Celsius para Fahrenheit.
3. **Dado Virtual** — sorteia um número de 1 a 6 e destaca quando cai o número 6.

## Como funciona a navegação

A navegação é feita por estado. Uma variável `telaAtual` guarda qual tela deve
ser desenhada. Ao tocar em um botão, o valor dessa variável muda e o Compose
redesenha a tela correspondente através de uma estrutura `when`.

```
enum class Tela { MENU, CONTADOR, CONVERSOR, DADO }
```

## Como executar

1. Abra o projeto no Android Studio.
2. Aguarde o Gradle sincronizar.
3. Rode em um emulador ou dispositivo físico (Run 'app').

## Ambiente

- Linguagem: Kotlin
- UI: Jetpack Compose (Material 3)
- minSdk 24 / targetSdk 34
