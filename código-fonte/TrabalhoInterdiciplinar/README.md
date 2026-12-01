## IMAGENS DA APLICACAO 

### Tela login
![Tela login](img/LOGIN.png)


### Tela principal
![Tela principal](img/TELA_PRINCIPAL.png)


### Tela receita e cadastro de receitas
![Tela receita](img/TELA_RECEITAS.png)
![Tela cadastro](img/CAD_RECEITAS.png)


### Tela despesa e cadastro de despesas
![Tela despesas](img/TELA_DESPESAS.png)
![Tela cadastro](../imagem/CAD_DESPESAS_NOVO.png)


### Tela Categoria e relatorio
![Tela categoria](img/TELA_CATEGORIA.png)
![Tela relatorio](img/TELA_RELATORIO.png)


## IMAGENS DO BANCO DE DADOS

### Categorias
![Tela despesas](img/BD_CATEGORIAS.png)


### Transacoes
![Tela despesas](img/BD_TRANSACOES.png)


### Users
![Tela despesas](img/BD_USERS.png)


## Atualizações solicitadas

- As despesas podem ser classificadas como **Casa**, **Trabalho** ou **Ambos**.
- O cadastro separa **valor previsto** e **valor pago**, inclusive permitindo registrar uma despesa ainda não paga (R$ 0,00 pago).
- A lista de despesas exibe a classificação e os dois valores.
- Os totais financeiros de despesas consideram o valor efetivamente pago.
- A aplicação adiciona os novos campos automaticamente em bancos existentes, preservando os registros anteriores.


## Correções desta versão

- A visão geral abre automaticamente no mês mais recente que possui movimentações cadastradas.
- Os totais da visão geral somam todas as receitas e despesas do mês selecionado.
- O gráfico e o resumo por categoria são atualizados com os registros desse mês.
- O relatório abre sem limitar o período, mostrando todo o histórico por padrão.
- O relatório agora apresenta tanto os totais por categoria quanto a lista detalhada de cada receita e despesa.
- As despesas consideram o valor efetivamente pago nos totais financeiros.
- Os filtros de data do relatório continuam disponíveis para consultar períodos específicos.

**Importante:** os dados existentes no arquivo `database/financeiro.db` foram preservados. Ao iniciar o sistema, as novas colunas necessárias são adicionadas automaticamente ao banco existente.
