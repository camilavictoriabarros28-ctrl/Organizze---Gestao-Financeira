# Organizze+ | Sistema de Gestão Financeira

> **Seu negócio, em equilíbrio.**

O **Organizze+** é uma aplicação web de gestão financeira desenvolvida para auxiliar pequenos estabelecimentos no controle e na organização de suas movimentações financeiras.

A plataforma permite registrar receitas e despesas, administrar categorias personalizadas, acompanhar indicadores financeiros e gerar relatórios gerenciais, proporcionando uma visão mais clara da situação financeira do negócio.

O sistema foi desenvolvido como parte do projeto acadêmico da disciplina **Trabalho Interdisciplinar: Aplicações para Processos de Negócios**, no 2º semestre dos cursos de Análise e Desenvolvimento de Sistemas e Sistemas de Informação.

---

## Funcionalidades

### 🔐 Autenticação
- Tela de login para acesso ao sistema.
- Validação de e-mail e senha.

### 📊 Dashboard
- Visualização dos principais indicadores financeiros.
- Filtro por mês e ano.
- Indicadores de receitas, despesas, saldo e quantidade de movimentações.
- Gráfico comparativo entre receitas e despesas.
- Resumo financeiro por categoria.

### 💰 Gestão de Receitas
- Cadastro, edição, exclusão e consulta de receitas.
- Busca e filtros por data.
- Registro de descrição, cliente, valor, data e categoria.
- Identificação da forma de pagamento.
- Campo para observações adicionais.

### 💸 Gestão de Despesas
- Cadastro, edição, exclusão e consulta de despesas.
- Diferenciação entre valores previstos e valores pagos.
- Classificação das despesas.
- Associação a categorias e formas de pagamento.
- Busca e filtros por período.

### 🏷️ Categorias Personalizadas
- Criação, edição e exclusão de categorias.
- Separação entre categorias de receitas e despesas.
- Identificação visual por cores.

### 📑 Relatórios Financeiros
- Comparativo de receitas e despesas.
- Seleção de intervalos de datas personalizados.
- Apresentação de totais por categoria.
- Opção de impressão dos relatórios.

---

## Tecnologias utilizadas

| Tecnologia | Aplicação |
|---|---|
| Node.js | Ambiente de execução do back-end |
| SQLite | Banco de dados relacional |
| HTML5 | Estrutura das páginas |
| CSS3 | Estilização e layout |
| JavaScript | Lógica e interatividade da aplicação |

**Requisitos:** Node.js versão 18 ou superior e NPM instalado.

---

## Estrutura do banco de dados

O sistema utiliza o banco de dados **SQLite**, armazenado localmente no seguinte caminho:

`database/financeiro.db`

Entre as principais tabelas utilizadas estão:

**`categories` — Categorias**
- `id`: Identificador da categoria.
- `name`: Nome da categoria.
- `type`: Tipo da movimentação (`receita` ou `despesa`).
- `color`: Cor de identificação visual.
- `created_at`: Data de criação.

**`transactions` — Movimentações financeiras**
- `id`: Identificador da movimentação.
- `type`: Tipo da movimentação.
- `description`: Descrição.
- `amount`: Valor da movimentação.
- `date`: Data de registro.
- `category_id`: Referência à categoria.
- Campos complementares para cliente, forma de pagamento e controle de valores previstos e pagos.

---

## Como executar o projeto

### 1. Pré-requisitos

Antes de iniciar, certifique-se de ter instalado:

- [Node.js](https://nodejs.org/) — versão 18 ou superior.
- NPM — gerenciador de pacotes do Node.js.

### 2. Obter o código-fonte

Faça o download ou clone o repositório e acesse a pasta do projeto.

### 3. Instalar as dependências

Abra o terminal na pasta do projeto e execute:

```bash
npm install
```

### 4. Iniciar a aplicação

Execute o comando:

```bash
npm start
```

### 5. Acessar o sistema

Após a inicialização do servidor, abra o navegador e acesse:

**http://localhost:3000**

### Inicialização no Windows

Também é possível iniciar a aplicação pelo arquivo `INICIAR.bat`, localizado na pasta do projeto. Ele verifica e instala as dependências necessárias quando preciso e inicia o servidor automaticamente.

---

## Histórico de versões

| Versão | Descrição |
|---|---|
| **1.2.0** | Atualização do sistema com classificação das despesas e registro de valores previstos e pagos. |
| **1.0.0** | Primeira versão funcional do sistema de gestão financeira. |

---

## Equipe de desenvolvimento

- Camila Victória de Barros
- Carlos Gabriel Silva Costa
- Hugo Ferreira Silva
- Izadora Helena Pedrosa Soares Pereira
- Maria Luiza Martins dos Santos

**Orientador:** Gleisson Albergaria Amaral

---

*Projeto acadêmico desenvolvido para a disciplina Trabalho Interdisciplinar: Aplicações para Processos de Negócios.*
