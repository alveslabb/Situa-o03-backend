# Gestão de Consumo de Energia

## Descrição
Projeto desenvolvido para o SESI com o objetivo de registrar usuários e monitorar o consumo de energia elétrica de equipamentos e locais, identificando possíveis desperdícios.

## Diagrama de Classes
O diagrama de classes representa a estrutura do sistema, mostrando as classes Usuario e Consumo, seus atributos e relacionamentos.

## Tecnologias
- Node.js
- Express
- MariaDB
- JavaScript
- Insomnia
- Git e GitHub

## Funcionalidades
- Cadastro de usuários.
- Consulta, atualização e exclusão de usuários.
- Login de usuários.
- Cadastro de consumo de energia.
- Consulta, atualização e exclusão de consumo.
- Resumo da média de consumo de energia em kWh.

## Passo a passo para testar

### 1. Clonar o repositório
```bash
git clone URL_DO_REPOSITORIO
```

### 2. Entrar na pasta do projeto
```bash
cd backend_energia
```

### 3. Instalar as dependências
```bash
npm install
```

### 4. Configurar o banco de dados
- Abrir o XAMPP e iniciar o MySQL.
- Acessar o phpMyAdmin.
- Executar o script localizado em `db/script.sql`.

### 5. Iniciar o servidor
```bash
node server.js
```

### 6. Testar as rotas
Utilizar o Insomnia ou Postman para testar as rotas da API.

## Autor
Victor Alves
