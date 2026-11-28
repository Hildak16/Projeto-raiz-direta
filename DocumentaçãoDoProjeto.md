# Raiz Direta — Documentação da Arquitetura do Sistema

## 1. Introdução

O Raiz Direta é uma aplicação web desenvolvida para uma loja de produtos hortifrutigranjeiros. O sistema permite que os usuários consultem produtos, acessem suas contas e realizem pedidos.

O projeto utiliza uma arquitetura cliente-servidor, com separação entre a interface do usuário, a lógica da aplicação e o armazenamento dos dados.

## 2. Objetivo do sistema

O objetivo é desenvolver uma aplicação web capaz de organizar produtos, usuários e pedidos por meio de um banco de dados relacional, utilizando tecnologias que facilitam a manutenção e a implantação do sistema.

## 3. Tecnologias utilizadas

- **HTML:** estrutura das páginas da aplicação.
- **CSS:** estilização e organização visual das páginas.
- **JavaScript:** interatividade e comunicação entre o frontend e o backend.
- **Node.js:** ambiente de execução do JavaScript no servidor.
- **Express:** framework responsável pelas rotas e pelo processamento das requisições HTTP.
- **PostgreSQL:** sistema gerenciador de banco de dados relacional.
- **Docker:** ferramenta utilizada para construir e executar contêineres.
- **Docker Compose:** utilizado para configurar e coordenar os serviços da aplicação, conforme definido no arquivo de configuração.
- **GitHub:** plataforma utilizada para armazenar e versionar o código-fonte.
- **Docker Hub:** plataforma utilizada para publicar e distribuir a imagem Docker da aplicação.

## 4. Arquitetura do sistema

A arquitetura da aplicação é dividida em três camadas principais.

### 4.1. Camada de apresentação — Frontend

O frontend é composto por arquivos HTML, CSS e JavaScript, organizados na pasta `public`.

Essa camada é responsável por apresentar as páginas ao usuário, exibir os produtos, permitir a interação com o carrinho e enviar requisições ao servidor.

### 4.2. Camada de aplicação — Backend

O backend é desenvolvido com Node.js e Express, utilizando o arquivo `server.js` como ponto de entrada do servidor.

Suas responsabilidades incluem:

- Receber e processar requisições HTTP.
- Executar as rotas da API.
- Validar informações enviadas pelo frontend.
- Realizar operações de consulta e gravação no banco de dados.
- Gerenciar as funcionalidades de usuários, produtos e pedidos implementadas no sistema.
- Retornar respostas ao frontend.

### 4.3. Camada de persistência — Banco de dados

O PostgreSQL é responsável por armazenar os dados da aplicação de maneira persistente.

O backend realiza a comunicação com o banco utilizando o driver `pg`. As tabelas relacionais organizam as informações e utilizam chaves primárias e estrangeiras para estabelecer os relacionamentos entre os registros.

## 5. Modelo lógico do banco de dados

O banco de dados utiliza as seguintes tabelas principais:

### 5.1. Tabela `usuario`

Armazena os dados dos usuários cadastrados, incluindo identificador, nome, e-mail, senha e data de criação.

### 5.2. Tabela `produto`

Armazena os produtos disponíveis na loja, incluindo identificador, nome, descrição, preço, estoque, imagem e situação de ativação.

### 5.3. Tabela `pedido`

Registra os pedidos realizados, incluindo o usuário responsável, data do pedido, valor total, status, forma de pagamento, status do pagamento e endereço de entrega.

### 5.4. Tabela `item_pedido`

Armazena os produtos associados a cada pedido, incluindo quantidade, preço unitário e subtotal.

Essa tabela permite que um pedido contenha vários produtos e que um produto apareça em diferentes pedidos.

### 5.5. Tabela `session`

Utilizada para armazenar informações das sessões dos usuários quando configurada com o pacote `connect-pg-simple`.

## 6. Relacionamentos entre as tabelas

Os principais relacionamentos do banco de dados são:

- **Usuário e pedido:** um usuário pode realizar vários pedidos. Cada pedido pertence a um usuário.
- **Pedido e item_pedido:** um pedido pode possuir vários itens. Cada item está associado a um pedido.
- **Produto e item_pedido:** um produto pode aparecer em vários itens de pedidos. Cada item referencia um produto.

Esses relacionamentos são estabelecidos por meio de chaves estrangeiras, contribuindo para a integridade dos dados.

## 7. Fluxo de funcionamento da aplicação

O funcionamento geral do sistema ocorre da seguinte maneira:

1. O usuário acessa a aplicação pelo navegador.
2. O frontend apresenta as páginas e permite a interação com as funcionalidades disponíveis.
3. Quando necessário, o frontend envia uma requisição HTTP para o backend.
4. O servidor Express processa a requisição e realiza as validações necessárias.
5. O backend consulta ou modifica os dados no PostgreSQL.
6. O banco retorna os resultados ao servidor.
7. O backend envia uma resposta ao frontend, que atualiza as informações apresentadas ao usuário.

O navegador não precisa acessar diretamente o banco de dados, pois essa comunicação é realizada pelo backend.

## 8. Contêineres e implantação

O Docker é utilizado para empacotar a aplicação em uma imagem, definida a partir do arquivo `Dockerfile`.

O Docker Compose permite configurar os serviços necessários para executar o sistema, como a aplicação Node.js e o banco PostgreSQL, conforme a configuração do projeto.

A imagem da aplicação foi publicada no Docker Hub, permitindo sua distribuição e utilização em outros ambientes compatíveis.

O código-fonte e os arquivos de configuração são mantidos no GitHub para facilitar o versionamento e a colaboração.

É importante destacar que a imagem da aplicação não inclui automaticamente os dados do PostgreSQL. Para executar o projeto em outro ambiente, é necessário configurar o banco, as variáveis de ambiente e os serviços correspondentes.

## 9. Segurança e manutenção

Algumas medidas importantes para a evolução do projeto são:

- Manter senhas e credenciais fora do repositório público.
- Utilizar variáveis de ambiente para configurações sensíveis.
- Armazenar senhas de usuários utilizando algoritmos seguros de hash.
- Configurar adequadamente os cookies e as sessões.
- Validar os dados recebidos pela API.
- Realizar testes das rotas, do banco de dados e das funcionalidades principais.

Essas medidas ajudam a tornar a aplicação mais segura e confiável.

## 10. Conclusão

A arquitetura do Raiz Direta organiza o sistema em camadas de apresentação, aplicação e persistência. Essa separação facilita a compreensão do funcionamento do projeto, a manutenção do código e a evolução das funcionalidades.

O uso do PostgreSQL permite armazenar e relacionar os dados da loja, enquanto o Docker contribui para padronizar a execução e facilitar a distribuição da aplicação.

O projeto reúne conceitos importantes de desenvolvimento web, bancos de dados relacionais, APIs e implantação de aplicações em contêineres.
