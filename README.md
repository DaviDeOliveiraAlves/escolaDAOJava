# Projeto Escola utilizando DAO - Java + JDBC

Este projeto foi desenvolvido para demonstrar na prática como funciona a **arquitetura em camadas** utilizando **Java** e **MySQL**, aplicando o padrão **DAO(Data Acess Object)**.

O sistema permite cadastrar alunos e listar alunos armazenando em um banco de dados.

---

## Objetivos do projeto

- separr responsabilidade no código
- Demonstrar a comunicação entre java e banco de dados
- Aplicar boas práticas como:
- DAO
- Model
- Factory de conexão
- evitar SQL injection
- Facilitar a manutenção e evolução do sistema

---

## Estrutura do projeto
<img width="342" height="182" alt="image" src="https://github.com/user-attachments/assets/153d1b0a-9bc5-426b-a54f-4eb699bc95b2" />

---

## Descrição das Camadas 💻

- Main (app)

  Responsável por:

  Interagir com o usuário via console

  Receber dados

  Chamar o DAO para salvar e listar alunos

  Não contém SQL, apenas regras de fluxo de aplicação

- Aluno (model)

  Representa a tabela alunos do banco de dados.

  Contém:

  Atributos (id, nome)

  Construtores

  Getters e Setters
