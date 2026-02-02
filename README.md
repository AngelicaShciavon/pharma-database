# Projeto Banco de Dados - Sistema Farmacêutico

Este repositório contém um projeto completo de banco de dados desenvolvido para simular um sistema farmacêutico. O trabalho cobre todas as etapas essenciais: modelagem, criação do banco, inserção de dados, consultas SQL simples e complexas, além de operações de atualização e exclusão.

## 📌 Objetivos do Projeto
- Entender o processo de **modelagem de dados**.
- Criar um banco de dados relacional com tabelas interligadas.
- Inserir dados simulando um cenário real.
- Executar consultas SQL para extrair informações relevantes.
- Realizar operações de manutenção (**UPDATE** e **DELETE**).

## 🧱 Estrutura do Banco de Dados
O banco foi modelado para representar um sistema farmacêutico, com as seguintes entidades principais:

- **Clientes**: informações pessoais e de contato.
- **Compras**: registros de compras realizadas.
- **Produtos**: catálogo de medicamentos e itens.
- **Produtos_Compras**: relação entre produtos e compras.
- **Receitas_Medicos**: prescrições médicas associadas às compras.
- **Médicos**: profissionais que emitem receitas.
- **Tipos_Produtos**: classificação dos produtos.
- **Fabricantes**: empresas responsáveis pela produção.

O diagrama relacional está disponível na pasta `/modelo`.

## 🚀 Como Executar
1. Instale um SGBD como **MySQL** ou **MariaDB**.
2. Clone este repositório:
   ```bash
   git clone https://github.com/seuusuario/projeto-banco-de-dados.git
Execute os scripts na seguinte ordem:

scripts/criacao_tabelas.sql

scripts/insercao_dados.sql

scripts/consultas_simples.sql

scripts/consultas_complexas.sql

scripts/atualizacao.sql

scripts/exclusao.sql

📊 Exemplos de Consultas
Algumas consultas implementadas:

Listar todas as compras realizadas por clientes.

Calcular o valor total de cada compra.

Consultar quais médicos prescreveram determinado produto.

Agrupar compras por cliente e por data.

Atualizar dados de clientes e produtos.

Excluir registros de compras ou clientes conforme necessidade.

📂 Estrutura do Repositório
Código
projeto-banco-de-dados/
│
├── README.md
├── modelo/
│   └── diagrama-esquema.png
├── scripts/
│   ├── criacao_tabelas.sql
│   ├── insercao_dados.sql
│   ├── consultas_simples.sql
│   ├── consultas_complexas.sql
│   ├── atualizacao.sql
│   └── exclusao.sql
└── documentacao/
    └── explicacao_projeto.md
👩‍💻 Autor
Projeto desenvolvido por Angelica – Santa Ernestina, SP
Finalizado em fevereiro de 2026.