Este guia reúne os procedimentos operacionais e boas práticas para a equipe de faturamento e vendas realizar a emissão, autorização e gestão de Notas Fiscais Eletrônicas de Saída (NF-e) dentro do Olist Tiny ERP.
---
## 1\. Pré-requisitos e Configurações Iniciais do Sistema

Antes de iniciar qualquer operação de emissão de saída ou registro de entrada, é fundamental garantir que a conta no ERP esteja devidamente homologada e configurada perante os órgãos fiscais.

### 1.1 Cadastro da Empresa e Certificado Digital

* **Dados Fiscais**: Confirme em `menu &gt; configurações` se os dados jurídicos da empresa estão atualizados: CNPJ, Inscrição Estadual (IE) e Código de Regime Tributário (Simples Nacional, Lucro Presumido ou Lucro Real).
* **Certificado Digital**: O certificado digital (modelo A1 no formato `.pfx`) deve estar instalado e ativado na conta. Ele é obrigatório para a assinatura digital dos XMLs e para a comunicação com os webservices da Sefaz (incluindo o buscador automático de notas de entrada).

### 1.2 Ambiente de Emissão (Homologação vs. Produção)

O ERP permite alternar entre o ambiente de testes e o ambiente com validade jurídica:

1. Acesse `menu &gt; início &gt; configurações &gt; aba notas fiscais &gt; Configuração da Nota Fiscal Eletrônica (NFe)`.
2. Em **Acesse a nova configuração de ambiente das notas fiscais**, selecione:
  * **Ambiente de Homologação**: Utilizado estritamente para testes de comunicação e validação de regras fiscais sem valor jurídico.
  * **Ambiente de Produção**: Gera notas fiscais oficiais com validade fiscal e comercial.
3. **Migração de Notas**: Caso existam notas pendentes criadas em ambiente de homologação, acesse `menu &gt; vendas &gt; notas fiscais`, selecione os documentos e utilize a opção `mais ações (...) &gt; migrar para o ambiente de produção`. *Atenção: notas autorizadas em homologação não possuem valor fiscal e não podem ser migradas.*

### 1.3 Parametrização do Cadastro de Produtos

Para evitar rejeições da Sefaz durante o faturamento ou a entrada, certifique-se de que cada item cadastrado possua:

* **NCM (Nomenclatura Comum do Mercosul)** e **Origem da Mercadoria** preenchidos corretamente.
* **Unidade de Medida** (ex: UN, CX, KG) adequada ao mercado interno.
* **Código CEST**, caso o produto esteja sujeito ao regime de Substituição Tributária.

---

## 2\. Emissão de Notas Fiscais de Saída (Faturamento)

O módulo de saídas permite registrar vendas, exportações, remessas e notas complementares.

### 2.1 Inclusão Manual de NF-e de Saída

Para criar uma nota fiscal do zero:

1. Acesse `menu &gt; vendas &gt; notas fiscais` e clique no botão **Incluir nota fiscal**.
2. **Dados Básicos**:
  * **Tipo de saída**: Selecione a finalidade da operação (ex: Venda, Remessa, Exportação).
  * **Natureza de operação**: Escolha a regra fiscal correspondente. A natureza selecionada carrega automaticamente a alíquota de impostos, a série da nota e a mensagem padrão para o campo *Observações do sistema*.
  * **Série e Numeração**: Preenchidos automaticamente conforme a sequência do ERP.
  * **Intermediador da Transação**: Se a venda foi realizada via marketplace ou plataforma externa, informe o intermediador correspondente.
3. **Destinatário**:
  * Informe o cliente (razão social/nome, CNPJ/CPF, Inscrição Estadual e endereço completo).
  * Defina o indicador de **Contribuinte ICMS** (Contribuinte ICMS, Isento ou Não Contribuinte).
  * Se o endereço de entrega for diferente do endereço de cobrança, marque a opção correspondente e informe o local de entrega.
4. **Produtos e Serviços**: Adicione os itens da venda, conferindo quantidade e preço unitário.
5. **Cálculo do Imposto**: Ative a chave **Cálculo ligado** para que o ERP aplique as alíquotas automáticas da natureza de operação.
6. **Transportador e Frete**: Selecione a modalidade de frete (CIF/FOB) e a transportadora cadastrada.
7. **Pagamento**: Defina as formas de recebimento e as condições de parcelamento.
8. **Dados Adicionais**: Selecione o depósito de estoque do qual saírão as mercadorias.
9. Clique em **Salvar**.

### 2.2 Geração de NF-e a partir do Pedido de Venda

Para otimizar o fluxo de faturamento no dia a dia:

1. Acesse `menu &gt; vendas &gt; pedidos de venda`.
2. **Em Lote**: Marque os pedidos desejados, clique no menu de **Mais Ações (...)** no rodapé e selecione **Gerar notas fiscais**.
3. **Individual**: No pedido desejado, utilize o menu de contexto `(...) &gt; Gerar nota fiscal`. O ERP transferirá automaticamente todos os dados do pedido para a nota fiscal pendente.

### 2.3 Transmissão e Autorização na Sefaz

A transmissão do arquivo XML assinado para a Secretaria da Fazenda pode ser realizada de três formas:

* **Logo após salvar**: Clique diretamente na opção **Autorizar no Sefaz**.
* **Pela listagem**: Em `menu &gt; vendas &gt; notas fiscais`, selecione as notas com situação pendente e clique no botão **Autorizar no Sefaz**.
* **Todas as Pendentes**: Utilize a função **Autorizar pendentes** para transmitir em lote todos os documentos aguardando envio.

### 2.4 Acompanhamento e Situação das Notas de Saída

Na listagem do ERP, as notas apresentam indicadores visuais de status:

* **● Azul (Autorizada)**: A nota foi validada e aceita pela Sefaz.
* **● Verde (Emitida DANFE)**: A nota está autorizada e o documento físico (DANFE) já foi impresso.
* **Erro no envio da NFe**: A Sefaz rejeitou o documento. Ao clicar no aviso, o ERP exibe a justificativa detalhada (ex: erro de IE, NCM inválido, divergência de alíquota). Após corrigir os dados no cadastro ou na nota, é obrigatório retransmitir a nota à Sefaz.

### 2.5 Emissões Especiais de Saída

* **Exportação Direta**: Na inclusão da nota, defina o *Tipo de saída* como **Exportação**, o *Tipo de pessoa* como **Estrangeiro** e selecione o país de destino. No cadastro do produto (aba *Outros*), defina a *Unidade Tributável* e o *Fator de conversão* exigidos no Portal da NF-e. Informe os dados de embarque (local e UF) antes de salvar e autorizar.
* **NF-e Complementar**: Acesse `menu &gt; vendas &gt; notas fiscais`, localize a nota autorizada de origem, clique no menu de contexto `(...) &gt; NFe complementar`. O sistema preencherá automaticamente a finalidade e os dados do cliente. Desligue o *Cálculo do imposto automático*, insira o item genérico de complemento com os valores orientados pela contabilidade, informe a nota de origem no campo de observações e autorize.
* **Produtos ANP (Combustíveis)**: Habilite o parâmetro *Exibir campos referentes a combustíveis* nas configurações da NFe. Na edição dos itens da nota, preencha o código do produto na tabela ANP para que a descrição oficial seja anexada ao XML e impressa na DANFE.

---

## 3\. Gestão Operacional de Notas Fiscais de Entrada (Fornecedores e Devoluções)

O módulo de **Notas de Entrada** (`menu &gt; suprimentos &gt; Notas de Entrada`) gerencia todas as mercadorias que ingressam no estabelecimento, sejam compras de fornecedores, devoluções de clientes, transferências ou importações.

### 3.1 Inclusão Manual de NF-e de Entrada

Utilizada para emitir notas próprias de entrada (como compra de produtor rural ou devoluções de clientes não emissores):

1. Acesse `menu &gt; suprimentos &gt; Notas de Entrada` e clique em **Incluir Nota Fiscal**.
2. Escolha o **Tipo de Entrada** (Emissão Própria, Terceiros, Importação ou CT-e).
3. Informe a **Natureza de Operação de Entrada** e preencha os dados do remetente/fornecedor.
4. Adicione os itens (a pesquisa aceita código SKU, EAN, descrição ou código do fabricante) e informe valores unitários e tributação.
5. Salve o documento e utilize o menu de contexto `(...) &gt; Enviar para o Sefaz`.

### 3.2 Importação de XML de Fornecedores

O ERP oferece três métodos para dar entrada nas notas de fornecedores:

#### Método A: Buscador Automático da Sefaz

* **Caminho**: `menu &gt; suprimentos &gt; Notas de Entrada &gt; Buscador de Notas`.
* **Como funciona**: O ERP consulta os servidores da Sefaz em busca de notas emitidas contra o CNPJ da empresa.
* **Requisitos e Limites**: Requer Certificado Digital A1 ativo. Existe um limite operacional de até 20 consultas por dia estabelecido pela Sefaz.

#### Método B: Importação Individual de XML

* **Caminho**: `menu &gt; suprimentos &gt; Notas de Entrada &gt; mais ações &gt; Importar XMLs da NFe`.
* **Passos**: Clique em *Incluir arquivo para importação*, selecione o arquivo XML do seu computador (tamanho máximo de 2MB) e confirme.

#### Método C: Importação em Lote (.ZIP)

* **Caminho**: `menu &gt; início &gt; ferramentas &gt; aba importações &gt; XMLs em Lote`.
* **Passos**: Selecione a opção *Importação de notas fiscais (NFe) emitidas por fornecedores*, faça o upload de um arquivo `.ZIP` (até 5MB, com os XMLs soltos na raiz da pasta compactada) e clique em **Agendar importação**. O processamento é realizado automaticamente pela fila do sistema.

### 3.3 Regras de Vínculo Automático de Produtos na Entrada

Ao importar o XML de um fornecedor, o ERP tenta associar os itens da nota fiscal aos produtos já existentes no estoque da conta, seguindo a hierarquia rígida de prioridade:

1. **Busca por EAN**: Procura um produto cadastrado com o mesmo código EAN/GTIN.
2. **Busca por Fornecedor + Código do Fabricante + Descrição**: Validação tripla exata.
3. **Busca por Fornecedor + Código do Fabricante**: Valida os dois campos cadastrais.
4. **Busca por Código do Fabricante + Descrição**: Validação dupla.
5. **Busca por Descrição**: Procura um produto com nome idêntico no ERP. *Se nenhuma das regras encontrar correspondência, o ERP cadastra o item como um* **Produto Novo** *, prevenindo duplicidades.*

### 3.4 Entrada de Conhecimento de Transporte (CT-e)

Para registrar os custos de frete sobre compras ou vendas:

* **Inclusão Manual**: Em `menu &gt; suprimentos &gt; Notas de Entrada &gt; incluir nota fiscal`, selecione o tipo *CT-e emitido por terceiros*, informe a chave de acesso (44 dígitos), a transportadora/prestador e os dados do imposto.
* **Importação por XML (Individual ou Lote)**: Acesse `mais ações &gt; importar XML da CTe`. Na tela de importação, defina a regra de conversão de CFOP (*Utilizar CFOP do XML* ou *Substituir CFOP conforme Tabela de Regras*). O cadastro de regras mapeia o CFOP de saída do transportador (ex: 5.353) para o CFOP de entrada da empresa (ex: 1.353).

### 3.5 Operações Especiais de Entrada

* **Nota de Importação Direta**: Selecione o tipo de entrada como *Importação* e o cliente/remetente como *Estrangeiro*. Preencha os dados da **Declaração de Importação (DI)** no cabeçalho da nota para replicar aos itens. Desligue o cálculo automático de impostos na seção de itens para inserir exatamente os valores informados pelo despachante/espelho da DI.
* **Contra Nota de Produtor Rural**: Requer natureza de operação específica com a opção *Compra de produtor rural* ativada. Ao selecionar essa natureza, o ERP habilita o campo *Nota fiscal do produtor rural referenciada*, onde deve ser inserida a chave ou número do documento do produtor.

---

## 4\. Integração com Estoque, Financeiro e Suprimentos

A gestão fiscal no ERP trabalha integrada aos módulos operacionais para manter o inventário e os saldos financeiros atualizados.

### 4.1 Lançamento e Estorno de Estoque

* **Em Notas de Saída**: O lançamento de estoque pode ser manual (`menu &gt; vendas &gt; notas fiscais &gt; selecionar notas &gt; mais ações &gt; lançar estoque`) ou automático, conforme parametrizado nas configurações de estoque. Ao lançar, selecione o depósito de onde a mercadoria será baixada.
* **Em Notas de Entrada**: Na entrada da nota, acesse o menu de contexto `(...) &gt; lançar estoque`. O ERP permite:
  * Cadastrar como novo produto.
  * Editar dados do produto existente.
  * Vincular a um produto cadastrado.
  * Definir o depósito físico de entrada.
  * Ignorar o lançamento de estoque de determinado item da nota.
* **Estorno**: Caso precise editar uma nota, acesse o menu de contexto `(...) &gt; estornar estoque`. *Atenção: notas com estoque ou contas já lançadas ficam bloqueadas para edição até que ocorra o estorno.*

### 4.2 Lançamento e Estorno Financeiro (Contas a Receber / Pagar)

* **Saídas (Contas a Receber)**: Selecione as notas emitidas e acione `mais ações &gt; lançar contas`. Caso o parâmetro de finanças esteja definido como automático, as contas serão geradas assim que a nota for emitida.
* **Entradas (Contas a Pagar)**: Acesse `menu &gt; suprimentos &gt; Notas de Entrada`, selecione o documento e acione `menu de contexto (...) &gt; lançar contas`. As parcelas serão geradas na aba de Contas a Pagar com base nos prazos e valores do documento.

### 4.3 Vinculação com Ordens de Compra

A integração entre o setor de compras e o recebimento físico ocorre através das Ordens de Compra:

* **Vínculo Automático**: Ocorre quando o fornecedor preenche o número da Ordem de Compra no campo `xPed` do XML de entrada.
* **Vínculo Manual**: Em `menu &gt; suprimentos &gt; Notas de Entrada`, acesse o menu de contexto `(...) &gt; gerenciar vínculo com ordem de compra`. Selecione a ordem de compra correspondente do mesmo fornecedor. É possível realizar o vínculo total ou parcial. Após o vínculo, o status da Ordem de Compra passa para **Atendida**.

---

## 5\. Rotinas Avançadas, Eventos Fiscais e Resolução de Problemas

### 5.1 Clonagem de Documentos Fiscais

Para acelerar o preenchimento de operações repetitivas ou devoluções:

* **Clonar Nota de Saída**: Cria uma cópia idêntica da nota no módulo de vendas (`menu de contexto (...) &gt; clonar nota`).
* **Clonar Saída para Entrada**: Gera uma nota de entrada a partir de uma nota de saída existente (`menu de contexto (...) &gt; clonar para entrada`). Selecione a natureza de entrada (ex: Devolução de Venda) e escolha se o preço dos itens será baseado no *Preço da Nota* ou no *Preço de Custo*.
* **Clonar Entrada para Saída**: Processo inverso (`menu &gt; suprimentos &gt; Notas de Entrada &gt; menu de contexto (...) &gt; clonar para saída`), ideal para devoluções de compras a fornecedores.

### 5.2 Eventos Fiscais e Manifesto do Destinatário

* **Carta de Correção Eletrônica (CC-e)**: Permite corrigir erros de menor gravidade (como dados do transportador, observações ou endereço parcial) em notas já autorizadas. Acesse o menu de contexto da nota `(...) &gt; carta de correção`, digite a justificativa e transmita à Sefaz. *Não permite corrigir valores, alíquotas, datas de emissão ou dados cadastrais do emitente/destinatário.*
* **Inutilização de Numeração**: Caso uma sequência de numeração seja saltada por falha técnica, acesse `mais ações &gt; inutilizar numeração`, informe a série e o intervalo de números e envie a justificativa à Sefaz.
* **Manifestação do Destinatário**: Exigida para validar o recebimento de NF-es de terceiros. Em `Notas de Entrada`, acesse `menu de contexto (...) &gt; manifestação` e selecione uma das opções:
  1. **Ciência da Emissão**: Declara ter conhecimento da nota emitida.
  2. **Confirmação da Operação**: Confirma o recebimento físico da mercadoria.
  3. **Operação não Realizada**: Informa à Sefaz que a compra foi cancelada ou a carga foi recusada.
  4. **Desconhecimento da Operação**: Declara uso indevido do CNPJ por terceiros.

### 5.3 Impressão, Exportação e Compartilhamento de DANFE

* **Opções de Impressão**: Na listagem de notas, selecione os documentos e clique em **Imprimir DANFEs**. Escolha entre os layouts:
  * **Padrão**: Formato A4 completo.
  * **Simplificado**: Formato compacto para e-commerce.
  * **Etiqueta**: Layout para impressoras térmicas (requer integração via aplicativo PrintNode).
* **Compartilhamento**: Acesse `menu de contexto (...) &gt; compartilhar` para enviar o XML e o PDF do DANFE diretamente ao cliente via e-mail ou WhatsApp.
* **Exportação em Lote**: Acesse `mais ações &gt; exportar notas fiscais` para baixar arquivos no formato XML compactado (`.ZIP`), planilha consolidada em Excel/CSV ou relatório unificado em PDF.

### 5.4 Resolução de Erros Frequentes da Sefaz

1. **Rejeição: Duplicidade com diferença na chave de acesso**:
  * *Causa*: O número da nota fiscal já foi transmitido anteriormente para a Sefaz.
  * *Solução*: Vá em `menu &gt; configurações &gt; aba vendas &gt; configuração da NFe`, desabilite temporariamente o parâmetro *Bloquear edição do número da nota fiscal*. Edite a nota rejeitada, altere o número para o próximo número vago na sequência, salve e retransmita. Lembre-se de reativar o bloqueio em seguida.
2. **Situação: Aguardando Protocolo ou Aguardando Recibo**:
  * *Causa*: Oscilação de comunicação entre o ERP e a Sefaz.
  * *Solução*: Na listagem de notas, acesse `menu de contexto (...) &gt; outras opções &gt; consultar situação da NFe na Sefaz`. Se o documento foi processado pela Sefaz, o status atualizará para *Autorizada*. Se não foi recebido, o ERP retornará a nota para *Pendente*, liberando o reenvio.
3. **Cancelamento Extemporâneo**:
  * Se o prazo legal de cancelamento (definido pela legislação do estado da empresa, geralmente 24 horas) expirou, o ERP montará o XML mas a Sefaz rejeitará o cancelamento. Nesses casos, consulte sua contabilidade para realizar a emissão de uma Nota Fiscal de Entrada de Devolução/Estorno.