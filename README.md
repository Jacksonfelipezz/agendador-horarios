# 🗓️ Agendador de Horários

> Sistema de gerenciamento e reserva de horários desenvolvido em Java para demonstrar organização de regras de negócio e persistência de dados.

![Java](https://img.shields.io/badge/java-%23ED8B00.svg?style=for-the-badge&logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/apache_maven-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)

## 📌 Sobre o Projeto
O Agendador de Horários é uma aplicação que simula o fluxo de marcação de compromissos. O foco principal aqui foi lidar com a lógica de disponibilidade e evitar conflitos de horários, um desafio comum em sistemas reais de agendamento (clínicas, consultorias, etc).

## 🚀 Funcionalidades
- **Cadastro de Agendamentos:** Registro de novos horários com validação.
- **Verificação de Disponibilidade:** Lógica para garantir que dois compromissos não ocupem o mesmo espaço de tempo.
- **Listagem Dinâmica:** Visualização clara dos horários já ocupados.

## 🛠️ Tecnologias e Conceitos Aplicados
- **Java Time API (java.time):** Uso rigoroso de `LocalDateTime` e `Duration` para manipulação precisa de datas (essencial para o Java moderno).
- **Coleções (Collections Framework):** Uso de `List`, `Set` ou `Map` para organizar os dados em memória.
- **Encapsulamento:** Proteção das regras de negócio dentro das entidades.

## 🧠 Desafios Superados
O maior desafio foi implementar a lógica que impede o "double booking" (agendamento duplo). Isso me ajudou a refinar o uso de condicionais complexas e a entender como estruturar objetos que representam intervalos de tempo.

## ⚙️ Como Testar
1. Clone o repositório.
2. Execute o `mvn clean install`.
3. Rode a classe principal para ver a simulação de agendamento no console.
