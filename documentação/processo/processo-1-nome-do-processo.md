## 3.3 Modelagem dos processos de negócio (BPMN)

### 3.3.1 Processo 1 – Gerenciamento de Receitas

O processo de gerenciamento de receitas acontece no espaço de estética, a partir do atendimento prestado a uma cliente, e tem como objetivo registrar no Organizze+ os valores recebidos pelos serviços realizados.

**Participantes:**

- **Cliente:** solicita o atendimento e efetua o pagamento.
- **Proprietária:** agenda e realiza o atendimento, registra a receita no sistema e consulta o painel de receitas.
- **Aplicação (Organizze+):** valida e armazena a movimentação e atualiza saldo e relatórios automaticamente.

**Início:** a cliente solicita um atendimento.

**Fim:** receita controlada e com histórico disponível para consulta.

**Tarefas:** agendar o atendimento, realizar o serviço, efetuar o pagamento, registrar a receita no app (serviço, valor e forma de pagamento), validar e armazenar a movimentação, atualizar saldo e relatórios e consultar o painel de receitas.

**Produtos do processo:** receita registrada no banco de dados, saldo atualizado e relatórios financeiros atualizados.

No cenário **AS-IS**, os recebimentos eram anotados de forma separada, sem integração com saldo ou relatórios, o que dificultava saber o quanto havia sido recebido. No cenário **TO-BE**, as atividades destacadas em verde passam a ser realizadas no Organizze+, tornando o controle automático e o histórico consultável.

#### 3.3.1.1 Modelagem BPMN

**AS-IS**

![Processo 1 - Receitas AS-IS](./imagem/BPMN_Processo1_Receitas_AS-IS.png)

**TO-BE**

![Processo 1 - Receitas TO-BE](./imagem/BPMN_Processo1_Receitas_TO-BE.png)

#### 3.3.1.2 Detalhamento das atividades do usuário (user tasks)

**Registra receita no app (serviço, valor, forma)**

| Campo | Tipo | Restrições | Valor default |
| --- | --- | --- | --- |
| Descrição | Caixa de texto | Obrigatório | |
| Cliente | Caixa de texto | Obrigatório | |
| Categoria | Seleção única | Obrigatório; apenas categorias do tipo receita | |
| Data | Data | Obrigatório; formato dd-mm-aaaa | Data atual |
| Forma de pagamento | Seleção única | Obrigatório (ex.: dinheiro, Pix, cartão de débito, cartão de crédito) | |
| Valor recebido | Número | Obrigatório; maior que zero | |

| Comandos | Destino | Tipo |
| --- | --- | --- |
| Salvar | Valida e armazena a movimentação | default |
| Cancelar | Retorna à tela de Receitas sem salvar | cancel |

**Consulta painel de receitas**

| Campo | Tipo | Restrições | Valor default |
| --- | --- | --- | --- |
| Mês de consulta | Seleção única | Mês/ano disponível no sistema | Mês atual |
| Filtro por descrição | Caixa de texto | Opcional | |
| Data inicial | Data | Opcional; formato dd-mm-aaaa | |
| Data final | Data | Opcional; não pode ser anterior à data inicial | |
| Lista de receitas | Tabela | Exibe descrição, cliente, categoria, data, forma de pagamento e valor | Receitas do mês atual |

| Comandos | Destino | Tipo |
| --- | --- | --- |
| Filtrar | Atualiza a lista de receitas | default |
| Nova receita | Início da atividade "Registra receita no app" | |
| Editar | Edição da receita selecionada | |
| Excluir | Exclusão da receita selecionada (com confirmação) | |
| Sair / Voltar | Fim do Processo 1 | cancel |

#### 3.3.1.3 Wireframes (user tasks)

*(Inserir aqui os wireframes das telas "Nova receita" e "Painel de receitas".)*

---
