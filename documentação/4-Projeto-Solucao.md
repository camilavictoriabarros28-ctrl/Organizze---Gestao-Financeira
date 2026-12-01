# 4. Projeto da Solução

## 4.1 Introdução

O Organizze+ é uma aplicação web desenvolvida para auxiliar no gerenciamento financeiro de um espaço de estética.
A solução permite controlar receitas e despesas, organizar categorias, acompanhar valores previstos e pagos e consultar relatórios financeiros.

## 4.2 Arquitetura da aplicação

A aplicação utiliza uma arquitetura cliente-servidor.

O funcionamento está dividido em três partes principais:

- **Interface do usuário:** desenvolvida com HTML, CSS e JavaScript, responsável pela apresentação das telas e interação com o usuário.
- **Servidor:** desenvolvido com Node.js e Express, responsável por processar as requisições e executar as operações do sistema.
- **Banco de dados:** utiliza SQLite, por meio da biblioteca sql.js, para armazenar as informações financeiras.

## 4.3 Tecnologias utilizadas

### HTML5
Utilizado para estruturar as páginas e os elementos da interface.

### CSS3
Utilizado para definir cores, fontes, espaçamentos, organização e aparência visual do sistema.

### JavaScript
Responsável pelas interações da interface, validações e comunicação com o servidor.

### Node.js
Ambiente utilizado para executar o servidor da aplicação.

### Express
Framework utilizado para gerenciar as rotas e requisições HTTP.

### SQLite e sql.js
Utilizados para armazenar e consultar os dados da aplicação em um banco de dados SQLite.

## 4.4 Estrutura do projeto

A aplicação está organizada da seguinte maneira:

- `server.js`: arquivo responsável pelo servidor e pelas operações relacionadas ao banco de dados.
- `package.json`: apresenta as informações e dependências do projeto.
- `package-lock.json`: registra as versões das dependências instaladas.
- `public/`: contém os arquivos da interface.
- `public/index.html`: estrutura das páginas.
- `public/css/style.css`: estilos visuais.
- `public/js/app.js`: funcionalidades e interações da aplicação.
- `database/financeiro.db`: arquivo do banco de dados.
- `img/`: imagens utilizadas para demonstrar as telas e a estrutura do banco de dados.
- `INICIAR.bat`: arquivo auxiliar para iniciar a aplicação no Windows.

## 4.5 Modelagem do banco de dados

O banco de dados utilizado é o SQLite e possui três tabelas principais.

### Tabela users

Armazena os dados dos usuários cadastrados.

Principais campos:

- id
- name
- email
- password_hash
- password_salt
- created_at

### Tabela categories

Armazena as categorias utilizadas para classificar receitas e despesas.

Principais campos:

- id
- name
- type
- color
- created_at

### Tabela transactions

Armazena as movimentações financeiras.

Principais campos:

- id
- type
- description
- client_name
- amount
- date
- category_id
- payment_method
- notes
- expense_scope
- planned_amount
- paid_amount
- created_at

O campo category_id relaciona uma movimentação à sua categoria.

## 4.6 Funcionalidades da solução

A aplicação disponibiliza:

- Autenticação de usuários.
- Cadastro, edição e exclusão de receitas.
- Cadastro, edição e exclusão de despesas.
- Gerenciamento de categorias.
- Classificação das despesas em Casa, Trabalho ou Ambos.
- Registro de valores previstos e pagos.
- Painel com resumo financeiro.
- Filtros para consulta de movimentações.
- Relatórios financeiros por período.
- Impressão de relatórios.

## 4.7 Classificação e controle das despesas

Uma das funcionalidades da solução é permitir que as despesas sejam classificadas conforme sua finalidade.

As classificações disponíveis são:

- **Casa:** despesas relacionadas à residência.
- **Trabalho:** despesas relacionadas às atividades profissionais.
- **Ambos:** despesas compartilhadas entre casa e trabalho.

Além disso, o sistema permite registrar separadamente o valor previsto e o valor efetivamente pago.
Essa funcionalidade facilita a comparação entre o planejamento financeiro e os gastos realizados.

## 4.8 Considerações finais

O projeto da solução apresenta a estrutura técnica do Organizze+, suas tecnologias, organização dos arquivos, funcionalidades e estrutura do banco de dados.
A aplicação reúne recursos que auxiliam na organização e no acompanhamento financeiro do estabelecimento.


