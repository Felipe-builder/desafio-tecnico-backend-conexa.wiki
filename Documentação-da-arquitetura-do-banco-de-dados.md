
# Documentação da arquitetura do banco de dados

## Objetivo

O objetivo desta documentação é descrever a arquitetura do banco de dados de um sistema de saúde. A arquitetura é baseada nos seguintes princípios:

  * **Requisitos de negócios:** A arquitetura deve atender aos requisitos de negócios do sistema de saúde.
  * **Escalabilidade:** A arquitetura deve ser escalável para atender às necessidades futuras do sistema.
  * **Segurança:** A arquitetura deve proteger os dados do sistema de saúde.

## Arquitetura

A arquitetura do banco de dados é composta pelos seguintes componentes:

  * **Bancos de dados:** O sistema de saúde usa dois bancos de dados:
    * **user_permission:** Armazena os relacionamentos entre usuários e permissões.
    * **patient_tb:** Armazena as informações dos pacientes.
  * **Tabelas:** As tabelas dos bancos de dados são as seguintes:
    * **user_permission_tb:**
      * **`id_user:`** Identificador do usuário.
      * **`id_permission:`** Identificador da permissão.
    * **doctor_tb:**
      * **`id:`** Identificador do médico.
      * **`cpf:`** CPF do médico.
      * **`full_name:`** Nome completo do médico.
      * **`specialty:`** Especialidade do médico.
    * **patient_tb:**
      * **`id:`** Identificador do paciente.
      * **`cpf:`** CPF do paciente.
      * **`full_name:`** Nome completo do paciente.
      * **`health_insurance:`** Plano de saúde do paciente.
    * **attendance_tb:**
      * **`id:`** Identificador do atendimento.
      * **`created_at:`** Data e hora do atendimento.
      * **`date_time:`** Data e hora do atendimento.
      * **`patient_id:`** Identificador do paciente.
      * **`full_name:`** Nome completo do médico.
      * **`health_insurance:`** Plano de saúde do paciente.
  
## Relações entre tabelas

As relações entre as tabelas são as seguintes:

* **user_permission_tb:**
  * **`id_user`** - `id` em `user_tb`
* **doctor_tb:**
  * **`id`** - `user_id` em `user_permission_tb`
* **patient_tb:**
  * **`id`** - `patient_id` em `attendance_tb`

## Modelo de segurança

O modelo de segurança do banco de dados é baseado nos seguintes princípios:

* **Autenticação:** Todos os usuários devem ser autenticados antes de acessar o banco de dados.
* **Autorização:** Os usuários devem ter permissões específicas para acessar os dados.
A autenticação é feita usando um nome de usuário e uma senha. A autorização é feita usando uma tabela de permissões. A tabela de permissões armazena os relacionamentos entre usuários e permissões.

## Conclusão

Esta documentação descreve a arquitetura do banco de dados de um sistema de saúde. A arquitetura é baseada nos princípios de requisitos de negócios, escalabilidade e segurança.
