# 2. Especificação do Projeto

## 2.1 Descrição do Sistema

O Organizze+ é uma aplicação web de gestão financeira desenvolvida para auxiliar no controle financeiro de um espaço de estética.
O sistema permite registrar receitas e despesas, organizar categorias, acompanhar movimentações financeiras e consultar relatórios, facilitando a visualização da situação financeira do estabelecimento.

## 2.2 Personas

As personas são representações fictícias dos possíveis usuários do sistema Organizze+. Elas foram elaboradas para identificar necessidades, objetivos e dificuldades que o sistema busca atender, considerando o controle financeiro de um pequeno estabelecimento.

### Persona – Mariana Oliveira (Proprietária de um estabelecimento)

* Idade: 35 anos
* Profissão: Proprietária de um espaço de estética e beleza
* Conhecimento em tecnologia: Básico a intermediário

Perfil: Mariana é proprietária de um pequeno espaço de estética. Ela é responsável por administrar o estabelecimento, acompanhar os recebimentos dos serviços prestados e controlar as despesas, como aluguel, água, energia, internet e compra de materiais.

Objetivos:

* Ter maior controle sobre as receitas e despesas do estabelecimento.
* Acompanhar o saldo financeiro mensal.
* Identificar quanto foi recebido e quanto foi gasto.
* Consultar relatórios para auxiliar nas decisões financeiras.

Dificuldades:

* Dificuldade para organizar as movimentações financeiras em anotações separadas.
* Falta de clareza sobre os valores realmente pagos.
* Dificuldade para visualizar o resultado financeiro do mês.

Como o Organizze+ irá ajudar:
O sistema permite cadastrar receitas e despesas, acompanhar os valores na visão geral e consultar relatórios financeiros, facilitando o acompanhamento da situação financeira do estabelecimento.

## 2.3 Requisitos Funcionais

Os requisitos funcionais representam as funcionalidades que o sistema oferece aos usuários.

- **RF01:** Permitir o cadastro de usuários.
- **RF02:** Permitir o acesso ao sistema por meio de login.
- **RF03:** Permitir o cadastro de receitas.
- **RF04:** Permitir a edição e exclusão de receitas.
- **RF05:** Permitir o cadastro de despesas.
- **RF06:** Permitir a edição e exclusão de despesas.
- **RF07:** Permitir o gerenciamento de categorias de receitas e despesas.
- **RF08:** Permitir a classificação das despesas como Casa, Trabalho ou Ambos.
- **RF09:** Permitir o registro de valores previstos e valores pagos das despesas.
- **RF10:** Apresentar um painel com resumo financeiro.
- **RF11:** Permitir a consulta das movimentações financeiras.
- **RF12:** Permitir a aplicação de filtros por descrição e período.
- **RF13:** Gerar relatórios financeiros por período.
- **RF14:** Permitir a impressão dos relatórios.

## 2.4 Requisitos Não Funcionais

- **RNF01:** O sistema deve possuir interface web de fácil utilização.
- **RNF02:** A aplicação deve utilizar banco de dados SQLite para armazenar as informações.
- **RNF03:** O sistema deve utilizar autenticação para controlar o acesso dos usuários.
- **RNF04:** A aplicação deve funcionar em navegadores web modernos.
- **RNF05:** O sistema deve apresentar informações financeiras de forma organizada.
- **RNF06:** A aplicação deve utilizar tecnologias que permitam sua execução em ambiente local.

## 2.5 Regras de Negócio

- **RN01:** Toda movimentação financeira deve possuir descrição, valor, data e categoria.
- **RN02:** As movimentações devem ser identificadas como receita ou despesa.
- **RN03:** As despesas devem possuir uma classificação: Casa, Trabalho ou Ambos.
- **RN04:** As despesas devem permitir o registro separado do valor previsto e do valor pago.
- **RN05:** Uma despesa pode ser cadastrada com valor pago igual a zero, indicando que ainda não foi paga.
- **RN06:** Os totais financeiros de despesas devem considerar o valor efetivamente pago.
- **RN07:** As categorias devem ser identificadas de acordo com seu tipo: receita ou despesa.

## 2.6 Tecnologias Utilizadas

O desenvolvimento do Organizze+ utiliza as seguintes tecnologias:

- **HTML5:** estrutura das páginas da aplicação.
- **CSS3:** estilização e organização visual da interface.
- **JavaScript:** implementação das funcionalidades e interações.
- **Node.js:** ambiente de execução do servidor.
- **Express:** gerenciamento das rotas e requisições da aplicação.
- **SQLite:** banco de dados utilizado para armazenar as informações.
- **sql.js:** biblioteca utilizada para trabalhar com o banco SQLite.

## 2.7 Estrutura do Sistema

O sistema é organizado em diferentes áreas:

### Login
Permite que o usuário acesse sua conta para utilizar a aplicação.

### Painel Principal
Apresenta um resumo financeiro com receitas, despesas, saldo e quantidade de movimentações, além de gráficos e informações por categoria.

### Receitas
Permite cadastrar, consultar, editar e excluir receitas, registrando informações como descrição, cliente, categoria, data, forma de pagamento e valor.

### Despesas
Permite cadastrar, consultar, editar e excluir despesas, incluindo classificação, categoria, data, forma de pagamento, valor previsto e valor pago.

### Categorias
Permite cadastrar e organizar categorias utilizadas para classificar receitas e despesas.

### Relatórios
Permite consultar informações financeiras por período, visualizar totais por categoria e imprimir relatórios.

## 2.8 Banco de Dados

O sistema utiliza o banco de dados SQLite, armazenado no arquivo `financeiro.db`.

As principais tabelas são:

- **users:** armazena os dados dos usuários.
- **categories:** armazena as categorias de receitas e despesas.
- **transactions:** armazena as movimentações financeiras, incluindo receitas e despesas.

## 2.9 Considerações Finais

A especificação do Organizze+ apresenta as principais funcionalidades, regras de negócio e tecnologias utilizadas no desenvolvimento da aplicação, servindo como referência para compreender o funcionamento do sistema.

