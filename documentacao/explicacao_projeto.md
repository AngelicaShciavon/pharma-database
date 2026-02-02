# Explicação do Projeto - Banco de Dados Farmácia

Este documento detalha o desenvolvimento do projeto de banco de dados **Farmácia**, explicando as decisões de modelagem, criação das tabelas, inserção de dados e consultas realizadas.

## 🎯 Objetivo
O objetivo foi criar um sistema de banco de dados relacional que simula o funcionamento de uma farmácia, permitindo:
- Cadastro de clientes, produtos, fabricantes e médicos.
- Registro de compras realizadas.
- Associação de produtos às compras.
- Registro de receitas médicas vinculadas às compras.

## 🧱 Modelagem
A modelagem foi feita com base em entidades e relacionamentos:
- **Clientes**: armazenam dados pessoais e de contato.
- **Compras**: registram transações feitas pelos clientes.
- **Produtos**: catálogo de medicamentos e itens vendidos.
- **Tipos de Produtos**: classificação dos produtos.
- **Fabricantes**: empresas responsáveis pela produção.
- **Produtos_Compras**: tabela de ligação entre compras e produtos.
- **Médicos**: profissionais que emitem receitas.
- **Receitas Médicas**: associam médicos e produtos comprados.

O diagrama relacional está disponível na pasta `/modelo`.

## ⚙️ Criação do Banco
O script `criacao_tabelas.sql` contém:
- Criação do schema `farmacia`.
- Definição das tabelas com suas chaves primárias.
- Definição dos relacionamentos com chaves estrangeiras.
- Configuração de índices para otimizar consultas.

## 📥 Inserção de Dados
O script `insercao_dados.sql` insere registros fictícios para simular:
- Clientes cadastrados.
- Produtos com preços e fabricantes.
- Compras realizadas.
- Receitas médicas vinculadas.

## 🔍 Consultas
Foram criados dois tipos de consultas:
- **Simples** (`consultas_simples.sql`): listagem de clientes, produtos e compras.
- **Complexas** (`consultas_complexas.sql`): cálculo do valor total das compras, agrupamento por cliente, consultas envolvendo médicos e receitas.

## ✏️ Atualização
O script `atualizacao.sql` demonstra como modificar dados já existentes, como:
- Alterar o tipo de produto.
- Atualizar preço de venda de um produto.
- Ajustar vínculos de fabricante ou tipo.

## ❌ Exclusão
O script `exclusao.sql` mostra como remover registros, por exemplo:
- Excluir um cliente.
- Excluir uma compra.
- Excluir um produto.

## 📌 Conclusão
Este projeto cobre todo o ciclo de vida de um banco de dados:
1. Modelagem
2. Criação
3. Inserção
4. Consultas
5. Atualização
6. Exclusão

Com isso, é possível compreender na prática como funciona um sistema relacional aplicado ao contexto de uma farmácia.
