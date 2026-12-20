# LeiloesTDSat — Sistema de Leilões

## Nome do projeto

LeiloesTDSat

## Sobre o projeto

O projeto consiste em um sistema informatizado para uma casa de leilões. O objetivo é automatizar as rotinas operacionais, permitindo o cadastro de produtos (nome e valor) e o gerenciamento dos itens para venda. O sistema possui telas de interface gráfica para cadastro de produtos e listagem, além de conexão com o banco de dados MySQL.

## Tecnologias utilizadas

* Java (Swing para as telas)
* MySQL (Banco de dados)
* JDBC (Conexão com o banco)



\## Configuração do Banco de Dados



Para que o sistema consiga conectar ao banco de dados MySQL, é necessário configurar a variável de ambiente `MYSQL\_PASSWORD` com a senha do usuário `root` do seu MySQL local. O código não armazena a senha diretamente por questões de segurança, pois o repositório é público.



Exemplo de configuração no Windows:

1\. Abra as Variáveis de Ambiente do Sistema.

2\. Crie uma nova variável de usuário chamada `MYSQL\_PASSWORD`.

3\. Defina o valor como a senha do seu MySQL.

4\. Reinicie o NetBeans após a configuração.

