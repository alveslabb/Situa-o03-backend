<<<<<<< HEAD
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


### 1. Entrar na pasta do projeto
```bash
cd backend_energia
```

### 2. Instalar as dependências
```bash
npm install
```

### 3. Configurar o banco de dados
- Abrir o XAMPP e iniciar o MySQL.
- Acessar o phpMyAdmin.
- Executar o script localizado em `db/script.sql`.

### 4. Iniciar o servidor
```bash
node server.js
```

### 5. Testar as rotas
Utilizar o Insomnia ou Postman para testar as rotas da API.

## Autor
Victor Alves
=======
# Situação 03 – Energia

## Contextualização

O SESI precisa de um sistema para registrar equipamentos ou locais e monitorar o consumo energético, identificando possíveis desperdícios.

## Modelo DER

![DER Energia](der_energia.png)

## Funcionalidades

### Usuários
- Cadastrar usuários.
- Listar usuários.
- Alterar usuários.
- Excluir usuários.

### Consumo
- Cadastrar consumo.
- Listar consumos.
- Alterar consumo.
- Excluir consumo.

### Outras funcionalidades
- Login.
- Resumo.

## Prints do Projeto

### Login
![Login](docs/login.png)

### Cadastro de Usuários
![Cadastrar usuários](/docs/cadastrar_usuarios.png)

### Listagem de Usuários
![Listar usuários](docs/listar_usuarios.png)

### Alteração de Usuários
![Alterar usuários](docs/alterar_usuarios.png)

### Exclusão de Usuários
![Excluir usuários](docs/excluir_usuarios.png)

### Cadastro de Consumo
![Cadastrar consumo](docs/cadastrar_consumo.png)

### Listagem de Consumos
![Listar consumos](docs/listar_consumos.png)

### Alteração de Consumo
![Alterar consumo](docs/alterar_consumo.png)

### Exclusão de Consumo
![Excluir consumo](docs/excluir_consumo.png)

### Resumo
![Resumo](docs/resumo.png)
>>>>>>> 3992df2 (upp2)
