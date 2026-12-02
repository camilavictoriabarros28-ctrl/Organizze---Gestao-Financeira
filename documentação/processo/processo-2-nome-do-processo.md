### 3.3.2 Processo 2 – Controle e Registro de Despesas

O processo de Controle e Registro de Despesas tem como objetivo organizar e acompanhar os gastos realizados pela proprietária durante suas atividades. Atualmente, esse processo acontece de maneira manual. Quando um fornecedor cobra ou entrega algum produto, a proprietária recebe a nota ou o boleto, que pode ser enviado em papel ou pelo WhatsApp. Em seguida, realiza o pagamento utilizando dinheiro ou sua conta pessoal.

Após o pagamento, a proprietária pode guardar o comprovante em uma gaveta. Porém, nem sempre isso acontece, o que pode ocasionar a perda de informações. No final do mês, precisa reunir os papéis e somar todas as despesas manualmente. Depois, compara os gastos com as receitas recebidas, muitas vezes fazendo esses cálculos mentalmente. Isso dificulta a identificação do lucro real e pode gerar informações imprecisas.

No processo proposto, será utilizado um aplicativo para facilitar o registro e o controle das despesas. Após receber a cobrança e realizar o pagamento, a proprietária deverá registrar a despesa diretamente no aplicativo, informando a categoria, o valor e uma foto do comprovante. A aplicação ficará responsável por armazenar e categorizar as despesas, além de gerar automaticamente um relatório mensal que compara as receitas e as despesas.

Por fim, a proprietária poderá analisar os resultados apresentados pelo sistema e tomar decisões financeiras com base em informações organizadas e atualizadas.

O processo conta com a participação de três envolvidos: o fornecedor, responsável por cobrar ou entregar os produtos; a proprietária, responsável por receber as cobranças, realizar os pagamentos e registrar as despesas; e a aplicação, responsável por armazenar e categorizar as movimentações e gerar os relatórios financeiros.

O processo começa quando o fornecedor realiza uma cobrança ou entrega um produto e termina quando a proprietária analisa o resultado financeiro e toma suas decisões.

**Principais produtos do processo:**
- Despesas registradas no aplicativo.
- Comprovantes de pagamento armazenados.
- Despesas organizadas por categorias.
- Relatório mensal de receitas e despesas.
- Resultado financeiro mais claro e preciso.

##### 3.3.2.1 Modelagem BPMN

O modelo BPMN foi dividido em duas representações:

**Processo atual (AS-IS):**

O primeiro modelo apresenta como o controle das despesas é realizado atualmente. A proprietária recebe a nota ou o boleto do fornecedor, realiza o pagamento com dinheiro ou conta pessoal e decide se guarda o comprovante em uma gaveta. No final do mês, reúne os papéis, soma os valores manualmente e compara as despesas com as receitas de cabeça. Esse processo dificulta o acompanhamento dos gastos e resulta em um lucro desconhecido ou impreciso.

![Processo 1-ASIS](../imagem/BPMN_Processo2_Despesas_AS-IS.png)

**Processo proposto (TO-BE):**

O segundo modelo apresenta a melhoria do processo com a utilização de um aplicativo. A proprietária recebe a cobrança, realiza o pagamento e registra a despesa no aplicativo, informando a categoria, o valor e uma foto do comprovante. Em seguida, a aplicação armazena e categoriza as informações e gera automaticamente um relatório mensal comparando as receitas e as despesas. Por fim, a proprietária analisa os resultados e toma decisões com base nos dados apresentados.

![Processo 1-ASIS](../imagem/BPMN_Processo2_Despesas_AS-IS.png)

##### 3.3.2.2 Detalhamento das atividades do usuário (user tasks)

#### Detalhamento das atividades

As atividades do usuário correspondem às ações realizadas pela proprietária dentro do processo de controle de despesas. No aplicativo proposto, foram identificadas duas atividades principais: registrar uma nova despesa e analisar o resultado financeiro.

**Atividade 1 – Registrar despesa**

Essa atividade permite que a proprietária registre os gastos realizados durante suas atividades. Para isso, deverá informar a categoria da despesa, o valor pago e anexar uma foto do comprovante. Também poderá informar a data e uma descrição para facilitar a identificação do gasto. Após confirmar o registro, o aplicativo armazenará e organizará automaticamente a movimentação.

| **Campo** | **Tipo** | **Restrições** | **Valor default** |
|---|---|---|---|
| Descrição da despesa | Caixa de Texto | Campo obrigatório | Vazio |
| Categoria | Seleção única | Campo obrigatório; categorias cadastradas | Vazio |
| Valor da despesa | Número | Maior que zero; campo obrigatório | Vazio |
| Data do pagamento | Data | Data válida | Data atual |
| Comprovante | Imagem | Foto do comprovante de pagamento | Vazio |
| Observações | Área de texto | Campo opcional | Vazio |

**Comandos**

| **Comandos** | **Destino** | **Tipo** |
|---|---|---|
| Salvar despesa | Armazena e categoriza a despesa | default |
| Cancelar | Painel financeiro | cancel |

**Atividade 2 – Analisar resultado financeiro**

Essa atividade permite que a proprietária visualize e analise o resultado financeiro do negócio. O aplicativo apresentará um relatório mensal com a comparação entre as receitas e as despesas registradas, facilitando a identificação dos gastos e do lucro obtido. Com essas informações, a proprietária poderá tomar decisões para melhorar a organização financeira.

| **Campo** | **Tipo** | **Restrições** | **Valor default** |
|---|---|---|---|
| Período de consulta | Seleção única | Diário, semanal ou mensal | Mensal |
| Data inicial | Data | Data válida | Primeiro dia do mês |
| Data final | Data | Não pode ser anterior à data inicial | Data atual |
| Total de receitas | Número | Somente visualização; calculado pelo sistema | Calculado pelo sistema |
| Total de despesas | Número | Somente visualização; calculado pelo sistema | Calculado pelo sistema |
| Resultado financeiro | Número | Receitas menos despesas | Calculado pelo sistema |
| Relatório financeiro | Tabela | Somente visualização | Dados registrados |

**Comandos**

| **Comandos** | **Destino** | **Tipo** |
|---|---|---|
| Consultar relatório | Exibe o relatório mensal de receitas e despesas | default |
| Limpar filtros | Tela de análise financeira |  |
| Voltar | Painel financeiro | cancel |

##### 3.3.2.3 Wireframes (user tasks)

**Wireframe 1 – Registrar despesa**

A tela de registro de despesas deverá apresentar um formulário simples para que a proprietária consiga cadastrar os gastos realizados. A tela deverá conter os seguintes elementos:

- Título: Registrar despesa.
- Campo para informar a descrição da despesa.
- Campo para selecionar a categoria do gasto.
- Campo para informar o valor pago.
- Campo para selecionar a data do pagamento.
- Opção para anexar uma foto do comprovante.
- Campo opcional para observações.
- Botão Salvar despesa.
- Botão Cancelar.

![CAD-DESPESA](../imagem/CAD_DESPESAS_NOVO.png)

**Wireframe 2 – Analisar resultado financeiro**

A tela de análise financeira deverá apresentar as informações de receitas e despesas de maneira organizada, facilitando a visualização do resultado financeiro do negócio. Deverá conter:

- Título: Relatório financeiro.
- Exibição do total de receitas.
- Exibição do total de despesas.
- Exibição do resultado financeiro (lucro ou prejuízo).
- Filtro para selecionar o período de consulta.
- Campos para selecionar a data inicial e final.
- Relatório com a comparação entre receitas e despesas.
- Tabela com as despesas organizadas por categoria.
- Botão Consultar relatório.
- Botão Limpar filtros.
- Botão Voltar.

![FINANCEIRO](../imagem/TELA_RELATORIO.png)

Essas telas têm como objetivo facilitar o controle dos gastos, evitar a perda de comprovantes, diminuir os registros manuais e permitir que a proprietária acompanhe melhor suas despesas e tenha uma visão mais clara do resultado financeiro do negócio.
