# Guia Prático de Treinamento: Emissão de Notas Fiscais de Saída e Faturamento no Olist Tiny ERP

Este guia reúne os procedimentos operacionais e boas práticas para a equipe de faturamento e vendas realizar a emissão, autorização e gestão de Notas Fiscais Eletrônicas de Saída (NF-e) dentro do Olist Tiny ERP.

---

## 1\. Pré-requisitos e Configurações Iniciais

Antes de iniciar qualquer emissão de nota fiscal, certifique-se de que a conta no ERP atende aos requisitos fiscais e cadastrais exigidos pela Secretaria da Fazenda (Sefaz):

* **Ambiente de Emissão:** A conta deve estar configurada no **Ambiente de Produção** para gerar notas com validade jurídica. Verifique em `menu &gt; início &gt; configurações &gt; aba notas fiscais &gt; Configuração da Nota Fiscal Eletrônica (NFe)`.
* **Credenciamento e Certificado Digital:** A empresa precisa estar autorizada a emitir notas na Sefaz do seu estado e possuir um Certificado Digital A1 ativo e instalado na conta.
* **Dados Cadastrais da Empresa:** É obrigatório que CNPJ, Inscrição Estadual (IE) e Código de Regime Tributário estejam preenchidos corretamente nas configurações gerais.
* **Natureza de Operação:** As regras fiscais e de cálculo de impostos devem estar previamente cadastradas (ex.: Venda de Mercadoria, Bonificação, Exportação).
* **Cadastro de Produtos:** Os itens a serem faturados devem conter a NCM correta, a origem da mercadoria e a unidade de medida padrão (unidade, fardo, caixa, etc.).

---

## 2\. Inclusão Manual de NF-e de Saída

A inclusão manual é indicada para vendas diretas ou operações específicas que não originaram de um pedido de venda automático no sistema.

### Passo a Passo da Operação:

1. Acesse o caminho: **menu lateral &gt; vendas &gt; notas fiscais** e clique no botão **incluir nota fiscal**.
2. **Dados da Nota Fiscal:**
  * **Tipo de Saída:** Selecione o tipo correspondente (Venda, Exportação, etc.).
  * **Finalidade da Nota:** Indique se é uma nota normal, complementar ou de ajuste.
  * **Natureza de Operação:** Escolha a regra de tributação aplicável.
  * **Série e Numeração:** Confirme se a série e o número sequencial estão corretos.
  * **Intermediador:** Se a venda foi realizada por plataforma ou marketplace intermediador, é obrigatório selecionar ou cadastrar o intermediador da transação.
3. **Dados do Destinatário:**
  * Informe o cliente (caso não esteja cadastrado, os dados inseridos na tela criarão o cadastro automaticamente ao salvar).
  * Verifique o campo **Contribuinte**, que define o indicador de IE do cliente (Contribuinte ICMS, Isento ou Não Contribuinte).
  * Se o endereço de entrega for diferente do de cobrança, marque a opção correspondente. Lembrando que a tributação segue o endereço de cobrança, a menos que o parâmetro de substituição esteja ativo nas configurações da NFe.
4. **Produtos e Serviços:**
  * Adicione os produtos que compõem a nota, informando quantidade e preço unitário.
5. **Cálculo do Imposto:**
  * Mantendo a opção **cálculo ligado** ativada, o sistema calculará os tributos automaticamente com base na Natureza de Operação selecionada.
6. **Transportador e Frete:**
  * Selecione a forma de envio e a transportadora previamente cadastradas na conta.
7. **Pagamento:**
  * Defina a forma de recebimento (pix, boleto, cartão, etc.) e as condições de pagamento (à vista, parcelado).
8. **Dados Adicionais e Conclusão:**
  * Selecione o depósito de estoque correspondente e inclua marcadores de identificação se necessário.
  * Revise todas as seções e clique em **salvar**.

---

## 3\. Geração de NF-e a partir dos Pedidos de Venda

Para otimizar a rotina operacional da equipe, o faturamento pode ser feito em lote diretamente da carteira de pedidos.

### Emissão em Lote (Múltiplos Pedidos):

1. Acesse **menu &gt; vendas &gt; pedidos de venda**.
2. Marque os pedidos que estão prontos para faturamento.
3. Clique em **mais ações (...) &gt; gerar notas fiscais**.

### Emissão Individual (Único Pedido):

1. Na listagem de pedidos, clique no **menu de contexto (...)** ao lado do pedido desejado e selecione **gerar nota fiscal**.
2. Ou abra o pedido de venda, clique em **mais ações (...)** e selecione **gerar nota fiscal**.

Após a geração, o sistema direcionará automaticamente a equipe para o módulo de **Notas Fiscais**, onde os documentos gerados permanecerão na situação de **Pendentes** até a transmissão.

---

## 4\. Transmissão e Autorização na SEFAZ

Após salvar ou gerar as notas, elas precisam ser enviadas para validação da Sefaz.

### Formas de Transmissão:

* **Logo após salvar:** Clique diretamente na opção **Autorizar no Sefaz** na tela de confirmação.
* **Pela listagem de notas:** Marque as notas desejadas na listagem e clique em **Autorizar no Sefaz**.
* **Envio em lote de todas as pendentes:** Clique no botão **Autorizar pendentes** para transmitir de uma só vez todas as notas salvas.

### Monitoramento de Status:

* **Círculo Azul:** Nota autorizada com sucesso na Sefaz.
* **Círculo Verde:** Nota autorizada e com a DANFE já impressa.
* **Erro no Envio / Rejeição:** O sistema exibirá a indicação de erro com a justificativa retornada pela Sefaz. A equipe deve corrigir o dado apontado (ex.: NCM incorreto, CPF/CNPJ inválido) e realizar um novo envio da nota.
* **Rejeição por Duplicidade:** Caso a Sefaz informe que o número da nota já foi utilizado, é necessário desabilitar temporariamente o bloqueio de edição de numeração nas configurações, alterar o número da nota para um número inédito, salvar e transmitir novamente.

---

## 5\. Impressão, Compartilhamento e Integrações Financeira/Estoque

### Impressão da DANFE:

* Selecione as notas autorizadas e clique em **imprimir Danfes**.
* O ERP oferece os layouts **Padrão**, **Simplificado** e **Etiqueta** (este último integrado via PrintNode).

### Compartilhamento com o Cliente:

* Acesse o menu de contexto da nota e selecione **compartilhar**.
* O documento pode ser enviado por **e-mail** (permitindo múltiplos destinatários separados por vírgula) ou via **WhatsApp**, gerando um link compartilhável da NF-e.

### Integração com Estoque e Financeiro:

* **Lançamento de Estoque:** Se a conta estiver configurada para lançamento manual, selecione a nota e clique em **menu de contexto (...) &gt; lançar estoque**, confirmando o depósito de saída.
* **Lançamento de Contas:** Para registrar o contas a receber, acesse **menu de contexto (...) &gt; lançar contas**.
* **Estorno:** Caso uma nota precise ser editada ou corrigida antes do envio, é obrigatório realizar o estorno prévio dos lançamentos de estoque e de contas vinculados.

---

## 6\. Rotinas Especiais e Procedimentos Contingenciais

### Emissão de Nota de Exportação Direta:

* No produto, configure a **Unidade tributável** exigida pela Sefaz e o **Fator de conversão** (ex.: vendas em unidades no mercado interno que são tributadas em kg na exportação).
* Na inclusão da nota, selecione o **Tipo de saída: Exportação**, defina o **Tipo de pessoa: Estrangeiro**, escolha o país de destino e informe a **UF e o local de embarque**.

### Nota Fiscal Complementar:

* Indicada para complementar valores de tributos ou mercadorias não destacados na nota original.
* Na listagem, clique no menu de contexto da nota autorizada e selecione **NFe complementar**. Ajuste os itens e valores conforme orientação contábil, mantendo o cálculo automático desativado.

### Cancelamento e Carta de Correção (CC-e):

* **Carta de Correção:** Utilize para sanar erros simples que não alterem valores, impostos ou dados cadastrais essenciais.
* **Cancelamento:** Válido apenas para notas **autorizadas** e dentro do prazo legal estipulado pela Sefaz estadual. Acesse o menu de contexto da nota e escolha **cancelar NFe**.