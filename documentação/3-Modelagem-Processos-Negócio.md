# 3. Modelagem dos Processos de Negócio

## 3.1 Introdução

A modelagem dos processos de negócio tem como finalidade apresentar como o sistema Organizze+ funciona e como os usuários realizam suas principais atividades dentro da aplicação.
O sistema foi desenvolvido para auxiliar na gestão financeira de um espaço de estética, permitindo organizar receitas, despesas, categorias e relatórios.

## 3.2 Processo de acesso ao sistema

O usuário acessa a aplicação por meio da tela de autenticação.
O sistema disponibiliza as seguintes ações:

- Criar uma conta informando nome, e-mail e senha.
- Entrar utilizando e-mail e senha cadastrados.
- Encerrar a sessão por meio da opção de sair.

Após a autenticação, o usuário tem acesso às funcionalidades do sistema.

## 3.3 Processo de gerenciamento de receitas

O processo de gerenciamento de receitas permite registrar os valores recebidos pelo estabelecimento.

Etapas:

1. O usuário acessa a opção Receitas.
2. Seleciona a opção Nova receita.
3. Informa a descrição da receita.
4. Informa o nome da cliente.
5. Seleciona a categoria.
6. Informa a data e a forma de pagamento.
7. Informa o valor recebido.
8. Salva o registro.

Após o cadastro, a receita fica disponível para consulta, edição e exclusão.

## 3.4 Processo de gerenciamento de despesas

O processo de gerenciamento de despesas permite registrar e acompanhar os gastos do estabelecimento.

Etapas:

1. O usuário acessa a opção Despesas.
2. Seleciona Nova despesa.
3. Informa a descrição.
4. Seleciona a classificação da despesa: Casa, Trabalho ou Ambos.
5. Seleciona a categoria correspondente.
6. Informa a data e a forma de pagamento.
7. Informa o valor previsto.
8. Informa o valor efetivamente pago.
9. Salva o registro.

O sistema permite registrar despesas ainda não pagas, utilizando o valor pago igual a zero.

As despesas cadastradas podem ser consultadas, editadas e excluídas.

## 3.5 Processo de gerenciamento de categorias

O sistema permite organizar as movimentações financeiras por categorias.

Etapas:

1. O usuário acessa a opção Categorias.
2. Escolhe entre categorias de receitas ou despesas.
3. Pode cadastrar uma nova categoria.
4. Informa o nome, o tipo e a cor.
5. Salva o cadastro.

As categorias podem ser consultadas, editadas e excluídas, respeitando as regras de utilização dos registros financeiros.

## 3.6 Processo de consulta ao painel financeiro

O painel principal apresenta um resumo da situação financeira do estabelecimento.

São exibidas informações como:

- Total de receitas do mês.
- Total de despesas do mês.
- Saldo financeiro.
- Quantidade de movimentações.
- Gráfico de receitas e despesas.
- Resumo por categoria.
- Últimas movimentações registradas.

O usuário também pode selecionar o mês que deseja consultar.

## 3.7 Processo de geração de relatórios

O sistema permite consultar relatórios financeiros de acordo com um período selecionado.

Etapas:

1. O usuário acessa a opção Relatórios.
2. Informa a data inicial.
3. Informa a data final.
4. Seleciona Gerar relatório.
5. O sistema apresenta as receitas, despesas, resultado financeiro e quantidade de movimentações.
6. São apresentados os totais por categoria.
7. O usuário pode imprimir o relatório.

## 3.8 Fluxo geral do sistema

O fluxo geral de utilização pode ser representado pelas seguintes etapas:

1. Acesso à aplicação.
2. Autenticação do usuário.
3. Acesso ao painel financeiro.
4. Escolha da funcionalidade desejada.
5. Cadastro ou consulta das movimentações.
6. Armazenamento das informações no banco de dados.
7. Consulta dos resultados e relatórios.

## 3.9 Processo1 - AS IS e TO BE

![Processo 1-ASIS](../imagem/BPMN_Processo1_Receitas_AS-IS.png)
![Processo 1-TOBE](../imagem/BPMN_Processo1_Receitas_TO-BE.png)

## 3.10 Processo2 - AS IS e TO BE

![Processo 1-ASIS](../imagem/BPMN_Processo2_Despesas_AS-IS.png)
![Processo 1-ASIS](../imagem/BPMN_Processo2_Despesas_AS-IS.png)

## 3.11 Considerações finais

A modelagem dos processos permite compreender as principais atividades realizadas no Organizze+ e demonstra como as funcionalidades estão organizadas para auxiliar no controle financeiro do estabelecimento.
