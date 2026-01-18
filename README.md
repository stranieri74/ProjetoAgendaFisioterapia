ProjetoAgendaFisioterapia
Descrição do Projeto

O ProjetoAgendaFisioterapia é um sistema desenvolvido para auxiliar no gerenciamento de agendas de uma clínica de fisioterapia. O objetivo principal é organizar os atendimentos, controlar horários, pacientes e profissionais, proporcionando mais eficiência, organização e confiabilidade no processo de agendamento.

Este projeto foi desenvolvido com fins acadêmicos, aplicando conceitos de arquitetura de software, boas práticas de desenvolvimento e organização em camadas.

Objetivos

Gerenciar o agendamento de atendimentos de fisioterapia

Controlar pacientes, profissionais e usuários do sistema

Evitar conflitos de horários e duplicidade de agendamentos

Aplicar conceitos de arquitetura em camadas

Garantir segurança por meio de autenticação e autorização

Arquitetura do Sistema

O sistema utiliza o padrão Arquitetura em Camadas (Layered Architecture), promovendo melhor organização, manutenibilidade e escalabilidade.

Camadas:

Apresentação (API / Routes): Responsável por receber as requisições HTTP e retornar as respostas.

Serviços (Services): Contém as regras de negócio da aplicação.

Repositórios (Repositories): Responsável pelo acesso e manipulação dos dados.

Banco de Dados: Persistência das informações do sistema.

Tecnologias Utilizadas
Backend

Node.js

Next.js (API Routes)

TypeScript

Prisma ORM

JSON Web Token (JWT)

Banco de Dados

SQL Server

Funcionalidades

Cadastro de pacientes

Cadastro de profissionais

Cadastro de usuários do sistema

Agendamento de atendimentos

Listagem e controle da agenda

Autenticação e autorização de usuários

Autenticação

O sistema utiliza JWT (JSON Web Token) para controle de autenticação e autorização, garantindo que apenas usuários autenticados possam acessar os recursos protegidos da aplicação.

Como Executar o Projeto
Pré-requisitos

Node.js instalado

SQL Server configurado

Gerenciador de pacotes (npm ou yarn)

Passos
# Clonar o repositório
git clone https://github.com/seu-usuario/ProjetoAgendaFisioterapia.git


# Acessar o diretório do projeto
cd ProjetoAgendaFisioterapia


# Instalar as dependências
npm install


# Configurar as variáveis de ambiente (.env)


# Executar as migrações do Prisma
npx prisma migrate dev


# Iniciar o servidor
npm run dev
Estrutura de Pastas (Backend)
src/
├── app/
│   └── api/
├── services/
├── repositories/
├── prisma/
└── utils/
Testes

Os testes podem ser realizados por meio de ferramentas como Postman ou Insomnia, utilizando os endpoints disponibilizados pela API.

Documentação

A documentação técnica do sistema descreve a arquitetura, regras de negócio, fluxos e exemplos de código, sendo parte integrante do projeto acadêmico.

Contexto Acadêmico

Este projeto foi desenvolvido como parte de um trabalho acadêmico, com o objetivo de aplicar na prática os conhecimentos adquiridos nas disciplinas de desenvolvimento de software, banco de dados e arquitetura de sistemas.

Autor
José Oliveira

📄 Licença

Este projeto é de uso acadêmico e educacional.
