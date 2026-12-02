### 3.3.1 Processo 1 – Controle e Registro de Receitas

O processo de Controle e Registro de Receitas tem como objetivo organizar e acompanhar os valores recebidos pelos serviços prestados pela proprietária. Atualmente, esse processo acontece de maneira manual, com os atendimentos sendo agendados pelo WhatsApp ou anotados em um caderno. Após realizar o serviço, a proprietária recebe o pagamento em dinheiro, Pix ou cartão e registra o valor em um caderno ou na memória.

Quando o pagamento é realizado por Pix ou cartão, a proprietária precisa consultar manualmente o extrato bancário para conferir os valores recebidos. No final do mês, todas as receitas são somadas manualmente, o que pode causar erros, perda de informações e dificuldade para acompanhar o histórico financeiro.

No processo proposto, será utilizado um aplicativo para facilitar o registro e o controle das receitas. A proprietária continuará realizando os atendimentos e recebendo os pagamentos normalmente, porém registrará cada receita diretamente no aplicativo, informando o serviço realizado, o valor recebido e a forma de pagamento. O sistema ficará responsável por validar e armazenar as movimentações, atualizar automaticamente o saldo e gerar relatórios financeiros.

O processo conta com a participação de três envolvidos: o cliente, responsável por solicitar o atendimento e efetuar o pagamento; a proprietária, responsável por agendar os atendimentos, realizar os serviços e registrar as receitas; e a aplicação, responsável por armazenar as informações, atualizar os valores e disponibilizar o painel de receitas.

O processo começa quando o cliente solicita um atendimento e termina quando a proprietária consulta o painel de receitas, tendo todas as movimentações registradas e organizadas em um histórico financeiro.

**Principais produtos do processo:**
- Atendimentos agendados.
- Serviços realizados e pagamentos recebidos.
- Receitas registradas no aplicativo.
- Saldo financeiro atualizado automaticamente.
- Relatórios e histórico de receitas.

##### 3.3.1.1 Modelagem BPMN

O modelo BPMN foi dividido em duas representações:

**Processo atual (AS-IS):**

O primeiro modelo apresenta como o controle das receitas é realizado atualmente. A proprietária agenda os atendimentos pelo WhatsApp ou caderno, realiza o serviço, recebe o pagamento e anota os valores manualmente. Quando o pagamento é feito por Pix ou cartão, precisa consultar o extrato bancário. No final do mês, soma todos os valores manualmente, o que resulta em um controle financeiro impreciso e sem histórico organizado.

![Processo 1-ASIS](../imagem/BPMN_Processo1_Receitas_AS-IS.png)

**Processo proposto (TO-BE):**

O segundo modelo apresenta a melhoria do processo com a utilização de um aplicativo. Após realizar o serviço e receber o pagamento, a proprietária registra a receita no sistema, informando o serviço, o valor e a forma de pagamento. Em seguida, a aplicação valida e armazena a movimentação, atualiza automaticamente o saldo e os relatórios. Por fim, a proprietária consulta o painel de receitas, tendo acesso a informações organizadas e a um histórico financeiro.

![Processo 1-TOBE](../imagem/BPMN_Processo1_Receitas_TO-BE.png)

##### 3.3.1.2 Detalhamento das atividades do usuário (user tasks)

#### Detalhamento das atividades

As atividades do usuário correspondem às ações realizadas pela proprietária dentro do processo de controle de receitas. No aplicativo proposto, foram identificadas duas atividades principais: registrar uma nova receita e consultar o painel de receitas.

**Atividade 1 – Registrar receita**

Essa atividade permite que a proprietária registre os valores recebidos pelos serviços realizados. Para isso, deverá informar o nome do serviço, o valor recebido, a data e a forma de pagamento. Após confirmar o registro, o aplicativo valida e armazena automaticamente a movimentação financeira.

| **Campo** | **Tipo** | **Restrições** | **Valor default** |
|---|---|---|---|
| Serviço realizado | Caixa de Texto | Campo obrigatório | Vazio |
| Valor recebido | Número | Maior que zero; campo obrigatório | Vazio |
| Data do recebimento | Data | Campo obrigatório | Data atual |
| Forma de pagamento | Seleção única | Dinheiro, Pix ou Cartão | Vazio |
| Observações | Área de texto | Campo opcional | Vazio |

**Comandos**

| **Comandos** | **Destino** | **Tipo** |
|---|---|---|
| Salvar receita | Valida e armazena a movimentação | default |
| Cancelar | Painel de receitas | cancel |

**Atividade 2 – Consultar painel de receitas**

Essa atividade permite que a proprietária visualize as receitas registradas no aplicativo, acompanhe os valores recebidos e consulte o histórico financeiro. O painel apresenta as informações de forma organizada, permitindo acompanhar o saldo e os relatórios atualizados automaticamente pelo sistema.

| **Campo** | **Tipo** | **Restrições** | **Valor default** |
|---|---|---|---|
| Período de consulta | Seleção única | Diário, semanal ou mensal | Mensal |
| Data inicial | Data | Data válida | Primeiro dia do mês |
| Data final | Data | Não pode ser anterior à data inicial | Data atual |
| Total de receitas | Número | Somente visualização | Calculado pelo sistema |
| Histórico de receitas | Tabela | Somente visualização | Registros cadastrados |
| Forma de pagamento | Seleção única | Dinheiro, Pix ou Cartão | Todas |

**Comandos**

| **Comandos** | **Destino** | **Tipo** |
|---|---|---|
| Consultar | Exibe o painel de receitas | default |
| Limpar filtros | Painel de receitas |  |
| Voltar | Tela inicial do aplicativo | cancel |

##### 3.3.1.3 Wireframes (user tasks)

**Wireframe 1 – Registrar receita**

A tela de registro de receitas deverá apresentar um formulário simples para que a proprietária consiga cadastrar os pagamentos recebidos. A tela deverá conter os seguintes elementos:

- Título: Registrar receita.
- Campo para informar o serviço realizado.
- Campo para informar o valor recebido.
- Campo para selecionar a data do recebimento.
- Opções para selecionar a forma de pagamento (dinheiro, Pix ou cartão).
- Campo opcional para observações.
- Botão Salvar receita.
- Botão Cancelar.

![CAD-RECEITA](../imagem/CAD_RECEITAS.png)

**Wireframe 2 – Consultar painel de receitas**

A tela do painel deverá apresentar as informações financeiras de maneira organizada e de fácil visualização. Deverá conter:

- Título: Painel de receitas.
- Exibição do total de receitas recebidas.
- Exibição do saldo atualizado.
- Filtro para selecionar o período de consulta.
- Campos para selecionar a data inicial e final.
- Tabela com o histórico das receitas registradas.
- Informações sobre o serviço, valor, data e forma de pagamento.
- Botão Consultar.
- Botão Limpar filtros.
- Botão Voltar.

![PAINEL-RECEITA](../imagem/TELA_RECEITAS.png)

Essas telas têm como objetivo facilitar o controle financeiro da proprietária, diminuir os registros manuais, evitar erros nos cálculos e permitir que todas as receitas fiquem armazenadas em um único lugar.
