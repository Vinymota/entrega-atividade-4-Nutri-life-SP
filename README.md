# entrega-atividade-4-Nutri-life-SP
# 🥗 NutriLife SP – Modelagem e Manipulação de Banco de Dados Relacional

Gerenciamento inteligente de **agendamentos de consultas e exames nutricionais** para clínicas, com foco em organização, integridade e fluxo eficiente de informações.

---

## 🎯 Objetivo Principal
Implementar e manipular dados em um banco de dados relacional utilizando **SQL (DML)**, integrando o modelo lógico normalizado (**1FN, 2FN, 3FN**) com boas práticas de desenvolvimento, versionamento e compartilhamento de código via GitHub.

---

## 👥 Público-Alvo
- Pacientes
- Nutricionistas e profissionais de saúde
- Recepcionistas/administradores da clínica

---

## 🧠 Ideia Central do Minimundo (Minimundo)
O sistema gerencia agendamentos de consultas e exames em uma clínica nutricional em São Paulo, permitindo cadastro de pacientes e profissionais, alocação de salas e acompanhamento do status do atendimento.

---

## 🗂️ Entidades Principais
| Entidade | Descrição |
|---|---|
| **Paciente** | Pessoas atendidas pela clínica |
| **Profissional** | Nutricionistas e demais profissionais de saúde |
| **Consulta** | Tipos de consultas oferecidas |
| **Exame** | Exames que podem ser agendados |
| **Sala** | Ambientes onde ocorrem os atendimentos |
| **Agendamento** | Registro do horário marcado para paciente + profissional + sala |

---

## 🔗 Relacionamentos e Cardinalidades

- **Paciente – Agendamento** → `1:N` (1 paciente pode ter vários agendamentos)  
- **Profissional – Agendamento** → `1:N` (1 profissional pode atender vários agendamentos)  
- **Sala – Agendamento** → `1:N` (1 sala pode ser usada em vários agendamentos)  
- **Consulta – Agendamento** → `1:N` (cada consulta pode ter vários agendamentos)  
- **Exame – Agendamento** → `1:N` (cada exame pode ter vários agendamentos)

> Todos os relacionamentos são implementados por **Foreign Keys (FK)** na tabela `agendamento`.

---

## ✅ Normalização Aplicada

### 1FN ✔
- Todos os campos possuem **valores atômicos**
- Não existem colunas multivaloradas (ex: `Telefone1, Telefone2...`)
- Cada tabela possui uma **PK simples claramente definida**

### 2FN ✔
- Todas as tabelas possuem **PK simples**, portanto **não há dependências parciais**
- Colunas não-chave dependem completamente da PK

### 3FN ✔
- Não há dependências transitivas entre colunas não-chave
- Cada atributo descreve apenas sua própria tabela-base

---

## 🛠️ Ferramentas Utilizadas
Você pode executar os scripts nas seguintes ferramentas:
- **MySQL Workbench**
- **PostgreSQL PGAdmin**

---

## 🚀 Como Executar

1. **Criar o banco e as tabelas (DDL)**
```sql
source sql/ddl_create_tables.sql;
