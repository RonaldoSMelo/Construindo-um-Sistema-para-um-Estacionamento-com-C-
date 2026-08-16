# Sistema de Estacionamento - Desafio DIO

![.NET](https://img.shields.io/badge/.NET-5C2D91?style=for-the-badge&logo=.net&logoColor=white)
![C#](https://img.shields.io/badge/C%23-239120?style=for-the-badge&logo=c-sharp&logoColor=white)

Este projeto é a solução para o desafio "Construindo um Sistema para um Estacionamento com C#", parte da trilha .NET da DIO (Digital Innovation One).

## 📝 Contexto

O objetivo foi construir um sistema para gerenciar veículos em um estacionamento, permitindo realizar operações básicas como adicionar, remover e listar os veículos estacionados, além de calcular o valor cobrado com base no tempo de permanência.

## 🏗️ Estrutura do Projeto

O sistema foi modelado em torno da classe `Estacionamento`, cuja estrutura está detalhada no diagrama UML abaixo:

![Diagrama de classe estacionamento](diagrama_classe_estacionamento.png)

```mermaid
classDiagram
    class Estacionamento {
        - precoInicial : decimal
        - precoPorHora : decimal
        - veiculos : List~string~
        + AdicionarVeiculo() void
        + RemoverVeiculo() void
        + ListarVeiculos() void
    }
```

### Detalhes da Classe `Estacionamento`

**Atributos:**
- `precoInicial` (decimal): O valor base cobrado ao estacionar o veículo.
- `precoPorHora` (decimal): O valor cobrado por cada hora que o veículo permanece estacionado.
- `veiculos` (List<string>): Uma coleção para armazenar as placas dos veículos estacionados.

**Métodos:**
- `AdicionarVeiculo()`: Solicita ao usuário a placa do veículo e a adiciona à lista de veículos.
- `RemoverVeiculo()`: Verifica se o veículo está na lista. Se estiver, solicita o tempo de permanência e calcula o valor a pagar utilizando a fórmula: `precoInicial + (precoPorHora * horas)`. Em seguida, remove o veículo da lista.
- `ListarVeiculos()`: Exibe todos os veículos atualmente estacionados. Caso o estacionamento esteja vazio, exibe uma mensagem informativa.

## 💻 Menu Interativo

O programa conta com um menu interativo executado no console com as seguintes opções:

1. Cadastrar veículo
2. Remover veículo
3. Listar veículos
4. Encerrar

## 🚀 Solução Implementada

O código original foi aprimorado para atender a todos os requisitos propostos. As seções demarcadas com `TODO` foram implementadas na classe `Estacionamento.cs` garantindo o correto fluxo de entrada de dados, cálculos e validações.

---
**Desenvolvido por Ronaldo Melo**
