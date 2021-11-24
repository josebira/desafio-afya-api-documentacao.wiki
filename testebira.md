<h1 align="center">
<img src="https://imgur.com/gallery/Ybq3wEo" title="Teste Bira" />
</h1>

<h3 align="center">
  Teste Bira
</h3>

<p align="center">
  <a href="#sobre o projeto">Sobre o projeto</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#tecnologias">Tecnologias</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#iniciando">Iniciando</a>&nbsp;&nbsp;&nbsp;|&nbsp;&nbsp;&nbsp;
  <a href="#funcionalidades">Funcionalidades</a>
</p>

## 👨🏻‍💻 Sobre o projeto

- <p style="color: red;">Objetivo: Exercitar os conhecimentos adquiridos do treinamento

Meta:
Criar uma rede isolada para esta aplicação

Criar uma pipeline de infraestrutura para provisionar uma imagem que será utilizada em um cluster kubernetes(single master)

Criar uma pipeline para provisionar um cluster multi master utilizando a imagem criada na pipeline de infraestrutura 

Criar uma pipeline para provisionar o banco de dados (dev, stage, prod) que será utilizado nas aplicações que estarão no kubernetes. Esta base de dados, será provisionada em uma instância privada, com acesso a Internet via Nat Gateway na mesma vpc do kubernetes multi master 

Criar uma pipeline de desenvolvimento para deployar os ambientes de uma aplicação Java (dev, stage, prod) com ligação a um banco de dados mysql-server (utilizar o cluster kubernetes(multi master) provisionado pela pipeline de infraestrutura 

Todo processo será feito via código, utilizando (terraform, ansible, jenkins, shell)

Aplicação:
Sistema monolito simples onde contém uma área administrativa para administrar o CRUD de administradores(login, senha, cadastros)
https://github.com/torneseumprogramador/spring-web-youtube/tree/deploy-docker
</p>

Para ver o **Front-end**, clique aqui: [PomaLabs front-end](https://github.com/jhsmiranda/desafio-afya-front-end)</br>

### 💻 Desenvolvedores
- [José Henrique da Silva Miranda](https://github.com/jhsmiranda)
- [Gustavo Lening Godoy de Oliveira](https://github.com/gustavolening)
- [Fábio Henrique Dutra Costa](https://github.com/fdutrac)
- [Filipe Galdino Dantas](https://github.com/flipdantas)

## 🚀 Tecnologias

Tecnologias que utilizamos para desenvolver esta API Rest:

- [Node.js](https://nodejs.org/en/)
- [Express.js](https://expressjs.com/pt-br/)
- [TypeORM](https://typeorm.io/#/)
- [JWT](https://jwt.io/)
- [Swagger](https://swagger.io/)
- [Bcrypt](https://www.npmjs.com/package/bcrypt)
- [Express Validator](https://express-validator.github.io/)
- [Jest](https://jestjs.io/pt-BR/)
- [Axios](https://github.com/axios/axios)
- [Eslint](https://eslint.org/)
- [SuperTest](https://www.npmjs.com/package/supertest)

## 💻 Iniciando

- As instruções a seguir irão te guiar para que você crie uma cópia do projeto na sua máquina local.

### Pré-requisitos

- Configure um banco de dados [PostgreSQL](https://www.postgresql.org/) na sua máquina e crie um novo banco.

**Clone o projeto e acesse a pasta**

```bash
$ git clone https://github.com/fdutrac/desafio-afya-api/ && cd desafio-afya-api
```

**Siga as etapas abaixo**

Edite o arquivo "env_example" com as configurações do seu banco de dados:

```
DB_USER=seu_usuario
DB_PASSWORD=sua_senha
DB_HOST=seu_host
DB_PORT=sua_port
DB_NAME=nome_do_banco
JWT_SECRET=seu_segredo

```

```bash
# Instale as dependências
$ yarn

# Inicie o client
$ yarn start
```

Tudo pronto! Agora, basta acessar a aplicação, disponível em:
localhost:3000

Documentação dos endpoints disponível na rota:
localhost:3000/api-docs

Para acessar a API diretamente no seu browser, acesse https://clinica-pomarola-api.herokuapp.com/

## ⚙️ Funcionalidades
Funcionalidades que o sistema oferece:
- Cadastro e Login de Usuários
- Cadastro de Clientes e Especialistas
- Cadastro de Atendimentos e de Históricos de Prontuários
- Pesquisa
	- Busca de atendimentos por Status, Paciente, Especialista, Data de agendamento ou de atendimento
- Criação de Agendamentos
- Criptografia de senhas
- Sistema de autenticação de usuário
- Validação de requisições
- Mensagens de erro customizadas *user friendly*
- Documentação dos endpoints

## 📄 Licença

Este projeto está sob a licença de (PomaLabs).

