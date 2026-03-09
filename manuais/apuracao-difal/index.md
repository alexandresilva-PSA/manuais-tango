---
layout: manual
title: 1.4.Apuração do DIFAL
versao: '1.0'
toc:
- id: secao-1
  title: 0.0 Quebra de documentos
  items: []
- id: secao-2
  title: '[SharePoint](https://pradoconsultores.sharepoint.com/sites/Tax/Clientes/Forms/AllItems.aspx?id=%2Fsites%2FTax%2FClientes%2FLevantamento%20de%20Cr%C3%A9dito%2FDK%20Transportes%20Rodoviarios%20LTDA%2F01%2E%20Execu%C3%A7%C3%A3o%2FPIS%20e%20Cofins%2FDoc%2E%20Cliente%2F08%2E%20XML&viewid=ab2941b5%2D2a0a%2D47fe%2Db212%2D4b0590ae7172&newTargetListUrl=%2Fsites%2FTax%2FClientes&viewpath=%2Fsites%2FTax%2FClientes%2FForms%2FAllItems%2Easpx)'
  items: []
- id: secao-3
  title: 0.0 Quebra do XML do cliente
  items:
  - id: secao-3-1
    title: 1. Acessar a pasta dos arquivos XML NF-e
  - id: secao-3-2
    title: 2. Acessar a pasta do ano analisado
  - id: secao-3-3
    title: 3. Selecionar os arquivos
  - id: secao-3-4
    title: 4. Baixar os arquivos selecionados
  - id: secao-3-5
    title: 5. Copiar o arquivo baixado
- id: secao-4
  title: '[AnyDesk](tango-step-app://AnyDesk)'
  items: []
- id: secao-5
  title: Quebra EFD ICMS do Cliente
  items:
  - id: secao-5-1
    title: 6. Acessar o servidor através do AnyDesk
  - id: secao-5-2
    title: 7. Colar o arquivo copiado
  - id: secao-5-3
    title: 8. Extrair os arquivos
  - id: secao-5-4
    title: 9. Abrir a ferramenta TaxSheets
  - id: secao-5-5
    title: 10. Clicar em "Importar" e após em "CTE" ou "NF-e"
  - id: secao-5-6
    title: 11. Clicar em "Versão Prévia"
  - id: secao-5-7
    title: 12. Selecionar a opção "Pasta" ou "Arquivos"
  - id: secao-5-8
    title: 13. Selecionar os arquivos em formato .xml e clicar em "Abrir"
  - id: secao-5-9
    title: 14. Salvar a planilha na pasta desejada
  - id: secao-5-10
    title: 15. Copiar a planilha do servidor e salvar na pasta do cliente
- id: secao-6
  title: 2.0 Preenchimento do WP prado para analise do ICMS
  items: []
- id: secao-7
  title: '[Tax - Doc. Prado - Todos os Documentos](https://pradoconsultores.sharepoint.com/sites/Tax/Clientes/Forms/AllItems.aspx?id=%2Fsites%2FTax%2FClientes%2FFixos%2FCoprodia%2FRevis%C3%A3o%5FICMS%2FRevis%C3%A3o%5FICMS%5F2025%2F1%C2%BA%20Semestre%2F1%2E%20Execu%C3%A7%C3%A3o%2FDoc%2E%20Prado&viewid=ab2941b5%2D2a0a%2D47fe%2Db212%2D4b0590ae7172&newTargetListUrl=%2Fsites%2FTax%2FClientes&viewpath=%2Fsites%2FTax%2FClientes%2FForms%2FAllItems%2Easpx)'
  items:
  - id: secao-7-1
    title: 1. Quebrar o arquivo NF-e XML no taxcel
  - id: secao-7-2
    title: 2. Arquivo NF-e, XML para excel referente as notas fiscais de entradas
      do cliente, vamos utilzar somente a planilha "NFe"
  - id: secao-7-3
    title: 3. Na coluna EW "prod_NCM" que consta NCM dos produtos adquiridos pelo
      cliente e que eu vou pesquisar
  - id: secao-7-4
    title: 4. Link para acessar como é feito o passo a passo da consulta do NCM
- id: secao-8
  title: Limpar a planilha NF-e
  items:
  - id: secao-8-1
    title: 5. Detalhamento das colunas utilizadas, sendo esses campos importantes
      para conclusão da análise do DIFAL, já que tem informações de valores, impostos,
      origem, produtos e NCM
- id: secao-9
  title: Tratamento do relatorio do cliente
  items:
  - id: secao-9-1
    title: 6. Após efetuadas as exclusões das colunas da Planilha de quebra do XML
      que não são utilizadas é efetuada um tratamento na Relatório do cliente com
      a finalidade de incluir um coluna para inserir a chave de acesso da nota fiscal,
      já que no relatório do cliente não tem essa informação
  - id: secao-9-2
    title: 7. Para inserir a chave de acesso no relatório do cliente é feito via função
      procx, onde cruzo as informações da coluna B e D do relatório do cliente com
      as colunas O e M do registro C170 do SPED ICMS para que possa retornar a coluna
      N "CHV_NFE"
  - id: secao-9-3
    title: 8. Retorno de informações da coluna chave de acesso relatório cliente e
      feita inserção na Planilha de Apuração da Prado e verificação se todas as chaves
      de acessos estão devidamente corretas, conforme nota fiscal, valor e fornecedor
  - id: secao-9-4
    title: 9. Seleção de informações utilizadas pelo relatório cliente x planilha
      de quebra XML, para somente deixar as notas fiscais que serão devidamente analisadas
      pela Prado. Sendo que irão fazer parte da base de análise do DIFAL
  - id: secao-9-5
    title: 10. Acessar SharePoint Prado Consultores => Clientes => Fixos => Coprodia
      => Revisão ICMS
- id: secao-10
  title: '[Tax - Doc. Prado - Todos os Documentos](https://pradoconsultores.sharepoint.com/sites/Tax/Clientes/Forms/AllItems.aspx?id=%2Fsites%2FTax%2FClientes%2FFixos%2FCoprodia%2FRevis%C3%A3o%5FICMS%2FRevis%C3%A3o%5FICMS%5F2025%2F1%C2%BA%20Semestre%2F1%2E%20Execu%C3%A7%C3%A3o%2FDoc%2E%20Prado&viewid=ab2941b5%2D2a0a%2D47fe%2Db212%2D4b0590ae7172&newTargetListUrl=%2Fsites%2FTax%2FClientes&viewpath=%2Fsites%2FTax%2FClientes%2FForms%2FAllItems%2Easpx)'
  items:
  - id: secao-10-1
    title: 11. Click on Apuração DIFAL COPRODIA 1° SEMESTRE 2025.xlsx
  - id: secao-10-2
    title: 12. Planilha de apuração de DIFAL (Diferencial de Alíquota) Prado constando
      detalhamento do cálculo do DIFAL efetuado pelo cliente e Prado, com intuito
      de verificar a conformidade dos valores apurado. Sendo que já foi efetuado a
      consulta do NCM para verificação de beneficio fiscal
  - id: secao-10-3
    title: 13. Resumo do valor apurado do DIFAL por nota fiscal
  - id: secao-10-4
    title: 14. Comparativo do valor Apuração Cliente x Prado
- id: secao-11
  title: 3.0  Analise do ICMS das saídas do cliente
  items: []
- id: secao-12
  title: '[Tax - Doc. Prado - Todos os Documentos](https://pradoconsultores.sharepoint.com/sites/Tax/Clientes/Forms/AllItems.aspx?id=%2Fsites%2FTax%2FClientes%2FFixos%2FCoprodia%2FRevis%C3%A3o%5FICMS%2FRevis%C3%A3o%5FICMS%5F2025%2F1%C2%BA%20Semestre%2F1%2E%20Execu%C3%A7%C3%A3o%2FDoc%2E%20Prado&viewid=ab2941b5%2D2a0a%2D47fe%2Db212%2D4b0590ae7172&newTargetListUrl=%2Fsites%2FTax%2FClientes&viewpath=%2Fsites%2FTax%2FClientes%2FForms%2FAllItems%2Easpx)'
  items:
  - id: secao-12-1
    title: 1. Click on Coprodia_Revisão_ICMS_1°_SEMESTRE_2025_DM_10.25.xlsb
  - id: secao-12-2
    title: 2. EFD ICMS para seleção de blocos a serem utilizados na Revisão do ICMS
      Semestral
  - id: secao-12-3
    title: '3. Detalhamento de bloco do EFD ICMS que são transportados para a Planilha
      de Revisão Semestral da Prado: Bloco C170, C190, C197, E116, E220 e E250. Sendo
      que os blocos C refere-se as notas fiscais emitidas/recebidas pelo cliente e
      os blocos E refere-se a apuração de ICMS e ICMS S'
  - id: secao-12-4
    title: 4. Atualização das informações do registro C170 - tem por objetivo discriminar
      os itens da Nota Fiscal (mercadorias e/ou serviços constantes em Notas conjugadas),
      inclusive em operações de entrada de mercadorias acompanhadas de Nota Fiscal
      Eletrônica (NF-e) de emissão de terceiros.
  - id: secao-12-5
    title: 5. Atualização das informações do registro C190 - tem por objetivo representar
      a escrituração dos documentos fiscais totalizados por Código da Situação Tributária
      (CST), Código Fiscal de Operação e Prestação (CFOP) e Alíquota de ICMS. Lembramos
      que esse Registro é obrigatório apenas
  - id: secao-12-6
    title: 6. Atualização das informações do registro C197 - tem por objetivo detalhar
      outras obrigações tributárias, ajustes e informações de valores provenientes
      de documento fiscal do Registro C195, que podem ou não alterar o cálculo do
      valor do imposto.
  - id: secao-12-7
    title: 7. Atualização das informações do registro E116 - tem por objetivo discriminar
      os pagamentos realizados (débitos especiais) ou a realizar referentes à Apuração
      do ICMS – Operações Próprias.
  - id: secao-12-8
    title: 8. Atualização das informações do registro E220 - tem como objetivo discriminar
      os ajustes lançados nos Campos VL_OUT_CRED_ST, VL_OUT_DEB_ST e VL_DEDUÇOES_ST
      e os valores informados no Campo DEB_ESP_ST, todos do Registro E210 do Sped-Fiscal.
  - id: secao-12-9
    title: 9. Atualização das informações do registro E250 - deve ser apresentado
      para discriminar os pagamentos realizados (Débitos especiais) ou a realizar,
      referentes à apuração do ICMS devido por Substituição Tributária (ICMS-ST) do
      período, por Unidade da Federação (UF).
  - id: secao-12-10
    title: 10. Atualização das informações do Relatório Coprodia - Detalhamento das
      informações de saídas por nota fiscal e produto realizada pelo cliente
  - id: secao-12-11
    title: 11. Selecione T1_Apu_Rec - Resumo da apuração efetuada pelo cliente no
      registro E116
  - id: secao-12-12
    title: 12. Atualização das informações de T02_Resumo_CFOP - Resumo das informações
      prestadas pelo cliente no registro C190
  - id: secao-12-13
    title: 13. Selecione T03.1_Saídas - Nessa aba fazemos o confronto do ICMS Normal
      apurado pelo cliente em suas operações diárias por nota fiscal e produto vendidos,
      buscando identificar a conformidade tributária ideal e evitar autuações ou notificações
      fiscais por parte do ente estadual.
  - id: secao-12-14
    title: 14. Exemplo de revisão do produto açúcar com as informações constante no
      relatório do cliente
  - id: secao-12-15
    title: 15. Selecione o Relatório Cliente Coprodia, de onde é selecionada as informações
      fiscais por produto para que possa atualizar e confrontar com as análise efetuadas
      pela Prado
  - id: secao-12-16
    title: 16. Fazer filtro por produto para análise
  - id: secao-12-17
    title: 17. Pesquisar qual produto será analisado
  - id: secao-12-18
    title: 18. Ex. ACUCAR CRISTAL ESP. DOCE DIA 10X2KG
  - id: secao-12-19
    title: 19. Ex. ACUCAR AVARIADO KG
  - id: secao-12-20
    title: 20. ACUCAR CRISTAL ESP. DOCE DIA 30X1KG
  - id: secao-12-21
    title: 21. Click on Aplicar
  - id: secao-12-22
    title: 22. Selecione e copiar para colar na aba T03.1_Saídas
  - id: secao-12-23
    title: 23. Colar as informações selecionar na Aba T03.1_Saídas
  - id: secao-12-24
    title: 24. Validações do dados copiados para identificar se as fórmulas na planilha
      de análise estão de acordo com as informações transcrita do relatório do cliente,
      visando verificar se há inconsistências
---

## 0.0 Quebra de documentos
## [SharePoint](https://pradoconsultores.sharepoint.com/sites/Tax/Clientes/Forms/AllItems.aspx?id=%2Fsites%2FTax%2FClientes%2FLevantamento%20de%20Cr%C3%A9dito%2FDK%20Transportes%20Rodoviarios%20LTDA%2F01%2E%20Execu%C3%A7%C3%A3o%2FPIS%20e%20Cofins%2FDoc%2E%20Cliente%2F08%2E%20XML&viewid=ab2941b5%2D2a0a%2D47fe%2Db212%2D4b0590ae7172&newTargetListUrl=%2Fsites%2FTax%2FClientes&viewpath=%2Fsites%2FTax%2FClientes%2FForms%2FAllItems%2Easpx)


## 0.0 Quebra do XML do cliente


### 1. Acessar a pasta dos arquivos XML NF-e



<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/ca720a29-b39a-45ab-a578-4ae0fa8fd6e3/steps/1aeb756d-b248-417d-88cf-75a9056d68d4/9a88289f-68ea-46d7-b85e-e180eb301a15.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 2. Acessar a pasta do ano analisado
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/ca720a29-b39a-45ab-a578-4ae0fa8fd6e3/steps/4bc62b82-0496-4d5a-bcb6-59e0231358aa/69c8f8fd-1908-45ba-b1d3-6cb4aebc62bb.jpg?q=100&crop=focalpoint&fit=crop&fp-x=0.3457&fp-y=0.9050&fp-z=2.0000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 3. Selecionar os arquivos
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/ca720a29-b39a-45ab-a578-4ae0fa8fd6e3/steps/59226822-0748-4a59-a752-127dabd0d68f/89f94eb9-e130-494a-adfc-497ec9ddaf56.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=232&mark-y=363&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTQlMkMyREE3NUUmdz01MyZoPTM4JmZpdD1jcm9wJmNvcm5lci1yYWRpdXM9MTA%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 4. Baixar os arquivos selecionados
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/ca720a29-b39a-45ab-a578-4ae0fa8fd6e3/steps/c7cdc3b0-52ea-4cd7-92c7-3500ad815aa1/6876c175-6bb4-46da-ac08-41b1fc2b9763.jpg?q=100&crop=focalpoint&fit=crop&fp-x=0.7454&fp-y=0.3946&fp-z=2.0000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 5. Copiar o arquivo baixado
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/ca720a29-b39a-45ab-a578-4ae0fa8fd6e3/steps/2227bce5-638c-4acc-856b-da1d813d13ff/a93e2f7b-f206-4f1f-b98a-8a5bf8c2dcd7.jpg?q=100&crop=focalpoint&fit=crop&fp-x=0.3717&fp-y=0.2777&fp-z=2.0000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>


## [AnyDesk](tango-step-app://AnyDesk)


## Quebra EFD ICMS do Cliente


### 6. Acessar o servidor através do AnyDesk
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/ca720a29-b39a-45ab-a578-4ae0fa8fd6e3/steps/ee1b088d-31df-42b2-97dc-6d8788bfbe8a/502235d3-4bee-4e3c-9ca8-94b8137529ee.jpg?q=100&crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 7. Colar o arquivo copiado
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/ca720a29-b39a-45ab-a578-4ae0fa8fd6e3/steps/140ed64c-8f95-4a91-aa9a-faad318e35d7/ea217134-eca8-4258-9f47-8057bc7a1aca.jpg?q=100&crop=focalpoint&fit=crop&fp-x=0.4381&fp-y=0.4583&fp-z=2.0000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 8. Extrair os arquivos 

Obs: Somente será necessário caso tenha copiado arquivos zipados.

<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/ca720a29-b39a-45ab-a578-4ae0fa8fd6e3/steps/e3148e29-23a4-422d-aa7c-761a1aa89211/00da54fa-c6c1-47d1-b72e-d47b4aa5e58e.jpg?q=100&crop=focalpoint&fit=crop&fp-x=0.5266&fp-y=0.5520&fp-z=2.0000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 9. Abrir a ferramenta TaxSheets
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/ca720a29-b39a-45ab-a578-4ae0fa8fd6e3/steps/52bc7114-c62f-488d-8037-929bbf215774/35cc8ed7-38b6-44eb-ad48-a7e397f79582.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=579&mark-y=197&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTQlMkMyREE3NUUmdz0zMiZoPTMzJmZpdD1jcm9wJmNvcm5lci1yYWRpdXM9MTA%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 10. Clicar em "Importar" e após em "CTE" ou "NF-e"

Deverá selecionar o tipo de arquivo XML conforme os documentos fiscais que deseja transformar.

<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/ca720a29-b39a-45ab-a578-4ae0fa8fd6e3/steps/9d1d091f-e5fa-4be5-83f3-596b62edc700/7fa2525c-7ac2-4364-aa20-adcc5dc0d95a.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=253&mark-y=455&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTQlMkMyREE3NUUmdz05NyZoPTI3JmZpdD1jcm9wJmNvcm5lci1yYWRpdXM9MTA%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 11. Clicar em "Versão Prévia"
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/ca720a29-b39a-45ab-a578-4ae0fa8fd6e3/steps/3404e68a-072a-4b08-83b8-1e128957d42a/03cf39fe-4100-4d0b-8276-18b99c32bd31.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=560&mark-y=265&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTQlMkMyREE3NUUmdz0xMTEmaD0zNCZmaXQ9Y3JvcCZjb3JuZXItcmFkaXVzPTEw" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 12. Selecionar a opção "Pasta" ou "Arquivos"

Ao clicar em "Pasta" deverá selecionar apenas a pasta onde os arquivos estão e ao clicar em "Arquivos" deverá selecionar todos os arquivos que deseja transformar.

<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/ca720a29-b39a-45ab-a578-4ae0fa8fd6e3/steps/4e608c2b-3336-41bc-a09e-5dde2e498b3a/a3175c5f-c528-4da0-93c7-59c4557d285c.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=602&mark-y=390&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTQlMkMyREE3NUUmdz0yODAmaD03MSZmaXQ9Y3JvcCZjb3JuZXItcmFkaXVzPTEw" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 13. Selecionar os arquivos em formato .xml e clicar em "Abrir"
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/ca720a29-b39a-45ab-a578-4ae0fa8fd6e3/steps/33741845-1278-4c4c-bc29-97f3005a082f/713f5e60-b66c-43ff-b4bb-b073ee1bb86f.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=734&mark-y=519&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTQlMkMyREE3NUUmdz05OCZoPTM2JmZpdD1jcm9wJmNvcm5lci1yYWRpdXM9MTA%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 14. Salvar a planilha na pasta desejada
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/ca720a29-b39a-45ab-a578-4ae0fa8fd6e3/steps/99bd5355-e259-4f03-b6c8-7afa8c189d64/c9085378-35d7-4988-b81c-e1efcbfd9a9a.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 15. Copiar a planilha do servidor e salvar na pasta do cliente
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/ca720a29-b39a-45ab-a578-4ae0fa8fd6e3/steps/6e3dc413-6aca-4249-b354-cc2afc2f378d/f4ce45b7-4439-4529-924e-2e7e8444361a.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=332&mark-y=235&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTQlMkMyREE3NUUmdz0xMDYmaD0yNCZmaXQ9Y3JvcCZjb3JuZXItcmFkaXVzPTEw" class="img-screenshot" alt="Screenshot">
    </div>
</div>

<br/>

---

## 2.0 Preenchimento do WP prado para analise do ICMS
## [Tax - Doc. Prado - Todos os Documentos](https://pradoconsultores.sharepoint.com/sites/Tax/Clientes/Forms/AllItems.aspx?id=%2Fsites%2FTax%2FClientes%2FFixos%2FCoprodia%2FRevis%C3%A3o%5FICMS%2FRevis%C3%A3o%5FICMS%5F2025%2F1%C2%BA%20Semestre%2F1%2E%20Execu%C3%A7%C3%A3o%2FDoc%2E%20Prado&viewid=ab2941b5%2D2a0a%2D47fe%2Db212%2D4b0590ae7172&newTargetListUrl=%2Fsites%2FTax%2FClientes&viewpath=%2Fsites%2FTax%2FClientes%2FForms%2FAllItems%2Easpx)


### 1. Quebrar o arquivo NF-e XML no taxcel

entrada:[https://pradoconsultores.sharepoint.com/:u:/s/Tax/EQECn1bXbqBFtobZ2JFOG58BY3fTdzqgvnZf0YJN27KJFw?e=7xixfo](https://pradoconsultores.sharepoint.com/:u:/s/Tax/EQECn1bXbqBFtobZ2JFOG58BY3fTdzqgvnZf0YJN27KJFw?e=7xixfo)  
saída: [PlanilhaNotas\_2992025853.xlsx](https://pradoconsultores.sharepoint.com/:x:/r/sites/Tax/_layouts/15/Doc.aspx?sourcedoc=%7BED4B2D42-F1BC-4A4A-BEDA-74F9F6881AEF%7D&file=PlanilhaNotas_2992025853.xlsx&action=default&mobileredirect=true)



### 2. Arquivo NF-e, XML para excel referente as notas fiscais de entradas do cliente, vamos utilzar somente a planilha "NFe"
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/1148fcf8-a8b9-450b-a9e4-9b3a9bb23e47/steps/085d3b34-7681-4960-bd01-0b3c03dbe6b6/7b2c3be4-4b07-47aa-8e62-a36eabc86420.png?crop=focalpoint&fit=crop&fp-x=0.4872&fp-y=0.5529&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=-377&mark-y=148&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTQlMkMyREE3NUUmdz0xOTIyJmg9NTAyJmZpdD1jcm9wJmNvcm5lci1yYWRpdXM9MTA%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 3. Na coluna EW "prod_NCM" que consta NCM dos produtos adquiridos pelo cliente e que eu vou pesquisar

Selecionar o NCM do produto para pesquisa do beneficio fiscal no site: https://conta.e-auditoria.com.br/home 
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/1148fcf8-a8b9-450b-a9e4-9b3a9bb23e47/steps/b22415b8-2f3d-42ba-aae3-e1226c0b617e/9613cc73-bcc2-441b-beb5-977ec7b5f297.png?crop=focalpoint&fit=crop&fp-x=0.9333&fp-y=0.5529&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=-158&mark-y=148&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTQlMkMyREE3NUUmdz0yNTU3Jmg9NTAyJmZpdD1jcm9wJmNvcm5lci1yYWRpdXM9MTA%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 4. Link para acessar como é feito o passo a passo da consulta do NCM


## Limpar a planilha NF-e 


### 5. Detalhamento das colunas utilizadas, sendo esses campos importantes para conclusão da análise do DIFAL, já que tem informações de valores, impostos, origem, produtos e NCM

chv\_nfe\_Id ide\_cUF ide\_nNF ide\_dhEmi Nfe emit\_CNPJ emit\_CPF emit\_xNome emit\_enderEmit\_UF emit\_IE dest\_CNPJ dest\_xNome dest\_enderDest\_UF dest\_IE nItem\_nItem prod\_cProd prod\_xProd prod\_NCM prod\_CEST prod\_CFOP prod\_uCom  prod\_qCom   prod\_vUnCom   prod\_vProd   prod\_vFrete   prod\_vDesc   prod\_vOutro  imposto\_ICMS\_orig imposto\_ICMS\_CSOSN imposto\_ICMS\_CST  imposto\_ICMS\_vBC   imposto\_ICMS\_pICMS   imposto\_ICMS\_vICMS   imposto\_ICMS\_vICMSST   imposto\_ICMS\_pRedBC   imposto\_IPI\_vIPI

<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/1148fcf8-a8b9-450b-a9e4-9b3a9bb23e47/steps/b14a62f6-3a0c-4336-8f5b-9c5db3048057/1acbb7b0-7d81-49c9-adbe-b2aebbc579f1.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>


## Tratamento do relatorio do cliente


### 6. Após efetuadas as exclusões das colunas da Planilha de quebra do XML que não são utilizadas é efetuada um tratamento na Relatório do cliente com a finalidade de incluir um coluna para inserir a chave de acesso da nota fiscal, já que no relatório do cliente não tem essa informação
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/1148fcf8-a8b9-450b-a9e4-9b3a9bb23e47/steps/808c5b46-ec7b-4fc5-96dc-1134473ebc7a/634433e2-6a9e-429b-ad3a-b6bfebf4087a.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 7. Para inserir a chave de acesso no relatório do cliente é feito via função procx, onde cruzo as informações da coluna B e D do relatório do cliente com as colunas O e M do registro C170 do SPED ICMS para que possa retornar a coluna N "CHV_NFE"
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/1148fcf8-a8b9-450b-a9e4-9b3a9bb23e47/steps/aa941c77-689d-4b68-99ad-65c76e1d6dab/97e9e8ef-0b5b-43d4-ac4e-1f9067ed34cf.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 8. Retorno de informações da coluna chave de acesso relatório cliente e feita inserção na Planilha de Apuração da Prado e verificação se todas as chaves de acessos estão devidamente corretas, conforme nota fiscal, valor e fornecedor
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/1148fcf8-a8b9-450b-a9e4-9b3a9bb23e47/steps/fdb03565-834c-43d3-8e85-020b5eb16ef0/8a5460ee-1aa4-4688-b9d9-cde3a80536c9.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 9. Seleção de informações utilizadas pelo relatório cliente x planilha de quebra XML, para somente deixar as notas fiscais que serão devidamente analisadas pela Prado. Sendo que irão fazer parte da base de análise do DIFAL
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/1148fcf8-a8b9-450b-a9e4-9b3a9bb23e47/steps/11171786-a721-4b45-aeb0-47b70518358e/c204f7e8-731e-4bb4-aeae-d5311d808502.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 10. Acessar SharePoint Prado Consultores => Clientes => Fixos => Coprodia => Revisão ICMS


## [Tax - Doc. Prado - Todos os Documentos](https://pradoconsultores.sharepoint.com/sites/Tax/Clientes/Forms/AllItems.aspx?id=%2Fsites%2FTax%2FClientes%2FFixos%2FCoprodia%2FRevis%C3%A3o%5FICMS%2FRevis%C3%A3o%5FICMS%5F2025%2F1%C2%BA%20Semestre%2F1%2E%20Execu%C3%A7%C3%A3o%2FDoc%2E%20Prado&viewid=ab2941b5%2D2a0a%2D47fe%2Db212%2D4b0590ae7172&newTargetListUrl=%2Fsites%2FTax%2FClientes&viewpath=%2Fsites%2FTax%2FClientes%2FForms%2FAllItems%2Easpx)


### 11. Click on Apuração DIFAL COPRODIA 1° SEMESTRE 2025.xlsx
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/1148fcf8-a8b9-450b-a9e4-9b3a9bb23e47/steps/74ed5062-4be2-4e32-9f8c-f0f1c5bcde65/63bd9a98-616c-4979-9201-1163ed749504.png?crop=focalpoint&fit=crop&fp-x=0.4779&fp-y=0.4609&fp-z=1.7286&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=311&mark-y=337&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTYlMkMyREE3NUUmdz01NzgmaD00NyZmaXQ9Y3JvcCZjb3JuZXItcmFkaXVzPTEw" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 12. Planilha de apuração de DIFAL (Diferencial de Alíquota) Prado constando detalhamento do cálculo do DIFAL efetuado pelo cliente e Prado, com intuito de verificar a conformidade dos valores apurado. Sendo que já foi efetuado a consulta do NCM para verificação de beneficio fiscal 
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/1148fcf8-a8b9-450b-a9e4-9b3a9bb23e47/steps/c22c9e03-4881-4158-89cf-a80f9e19abfd/45640c51-085d-45c8-bcd3-9e36a39a263d.png?crop=focalpoint&fit=crop&fp-x=0.5003&fp-y=0.5437&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=-4&mark-y=116&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTQlMkMyREE3NUUmdz0xMjA5Jmg9NTUxJmZpdD1jcm9wJmNvcm5lci1yYWRpdXM9MTA%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 13. Resumo do valor apurado do DIFAL por nota fiscal
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/1148fcf8-a8b9-450b-a9e4-9b3a9bb23e47/steps/7d3681fb-6a07-4f8f-98c8-f4ce566b168f/562bb3a8-5cd5-4543-83e9-92d6d785afe7.png?crop=focalpoint&fit=crop&fp-x=0.3621&fp-y=0.9436&fp-z=2.3260&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=419&mark-y=578&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTYlMkMyREE3NUUmdz0zNjMmaD05NiZmaXQ9Y3JvcCZjb3JuZXItcmFkaXVzPTEw" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 14. Comparativo do valor Apuração Cliente x Prado
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/1148fcf8-a8b9-450b-a9e4-9b3a9bb23e47/steps/0f49165a-9b88-4c16-8a4c-32e6a2bfd812/d1b59c81-d4ac-46a1-8945-5dde03b20820.png?crop=focalpoint&fit=crop&fp-x=1.1075&fp-y=0.5932&fp-z=1.0440&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=0&mark-y=122&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTYlMkMyREE3NUUmdz0yNjY5Jmg9NTg0JmZpdD1jcm9wJmNvcm5lci1yYWRpdXM9MTA%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>

<br/>

---

## 3.0  Analise do ICMS das saídas do cliente
## [Tax - Doc. Prado - Todos os Documentos](https://pradoconsultores.sharepoint.com/sites/Tax/Clientes/Forms/AllItems.aspx?id=%2Fsites%2FTax%2FClientes%2FFixos%2FCoprodia%2FRevis%C3%A3o%5FICMS%2FRevis%C3%A3o%5FICMS%5F2025%2F1%C2%BA%20Semestre%2F1%2E%20Execu%C3%A7%C3%A3o%2FDoc%2E%20Prado&viewid=ab2941b5%2D2a0a%2D47fe%2Db212%2D4b0590ae7172&newTargetListUrl=%2Fsites%2FTax%2FClientes&viewpath=%2Fsites%2FTax%2FClientes%2FForms%2FAllItems%2Easpx)


### 1. Click on Coprodia_Revisão_ICMS_1°_SEMESTRE_2025_DM_10.25.xlsb
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/c9b567ba-002c-4cc3-89f8-87a854ab5316/1a5c3f30-8312-44a7-801e-b512ec1df504.png?crop=focalpoint&fit=crop&fp-x=0.5007&fp-y=0.5288&fp-z=1.6023&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=288&mark-y=338&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTYlMkMyREE3NUUmdz02MjMmaD00NCZmaXQ9Y3JvcCZjb3JuZXItcmFkaXVzPTEw" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 2. EFD ICMS para seleção de blocos a serem utilizados na Revisão do ICMS Semestral
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/b8d60114-0cd4-40da-a729-d9b6a8794a5c/d5ded179-4200-4752-a2a8-dd516ac59e3c.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 3. Detalhamento de bloco do EFD ICMS que são transportados para a Planilha de Revisão Semestral da Prado: Bloco C170, C190, C197, E116, E220 e E250. Sendo que os blocos C refere-se as notas fiscais emitidas/recebidas pelo cliente e os blocos E refere-se a apuração de ICMS e ICMS S
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/95851779-5875-4404-8f33-ee06ed155a86/11919b6c-a3c6-46d2-9ee9-4bbef90480ed.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 4. Atualização das informações do registro C170 - tem por objetivo discriminar os itens da Nota Fiscal (mercadorias e/ou serviços constantes em Notas conjugadas), inclusive em operações de entrada de mercadorias acompanhadas de Nota Fiscal Eletrônica (NF-e) de emissão de terceiros.
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/fca5a47f-d3a1-4f09-ae0b-1b9aa7a8b7a1/d96c6986-c1b7-4d47-bf32-dd01a8536a39.png?crop=focalpoint&fit=crop&fp-x=0.6451&fp-y=0.9436&fp-z=2.8648&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=516&mark-y=545&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTYlMkMyREE3NUUmdz0xNjkmaD0xMTkmZml0PWNyb3AmY29ybmVyLXJhZGl1cz0xMA%3D%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 5. Atualização das informações do registro C190 - tem por objetivo representar a escrituração dos documentos fiscais totalizados por Código da Situação Tributária (CST), Código Fiscal de Operação e Prestação (CFOP) e Alíquota de ICMS. Lembramos que esse Registro é obrigatório apenas
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/a9488231-e7f6-4886-b19e-a3e232c646a6/de5f8a47-7029-4e7f-96fc-a7ad1f74f6b9.png?crop=focalpoint&fit=crop&fp-x=0.6852&fp-y=0.9436&fp-z=2.9470&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=513&mark-y=540&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTYlMkMyREE3NUUmdz0xNzQmaD0xMjImZml0PWNyb3AmY29ybmVyLXJhZGl1cz0xMA%3D%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 6. Atualização das informações do registro C197 - tem por objetivo detalhar outras obrigações tributárias, ajustes e informações de valores provenientes de documento fiscal do Registro C195, que podem ou não alterar o cálculo do valor do imposto.
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/c765fff2-f46c-4d03-8b8e-461807c7e022/c59d86ca-e347-47f3-9307-5638affbde07.png?crop=focalpoint&fit=crop&fp-x=0.7287&fp-y=0.9436&fp-z=3.3808&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=500&mark-y=513&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTYlMkMyREE3NUUmdz0xOTkmaD0xNDAmZml0PWNyb3AmY29ybmVyLXJhZGl1cz0xMA%3D%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 7. Atualização das informações do registro E116 - tem por objetivo discriminar os pagamentos realizados (débitos especiais) ou a realizar referentes à Apuração do ICMS – Operações Próprias.
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/e3d48b37-7682-4be3-9952-4ca7197caa91/223cfd62-6d0a-44eb-9dfa-7c7149c1b745.png?crop=focalpoint&fit=crop&fp-x=0.5155&fp-y=0.9436&fp-z=2.8705&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=517&mark-y=545&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTYlMkMyREE3NUUmdz0xNjcmaD0xMTkmZml0PWNyb3AmY29ybmVyLXJhZGl1cz0xMA%3D%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 8. Atualização das informações do registro E220 - tem como objetivo discriminar os ajustes lançados nos Campos VL_OUT_CRED_ST, VL_OUT_DEB_ST e VL_DEDUÇOES_ST e os valores informados no Campo DEB_ESP_ST, todos do Registro E210 do Sped-Fiscal.
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/3353f6f8-4b3c-4222-9ec2-f30ca7d365ec/61cca174-6f5a-420c-8681-91bebef8e966.png?crop=focalpoint&fit=crop&fp-x=0.5567&fp-y=0.9436&fp-z=2.8648&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=516&mark-y=545&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTYlMkMyREE3NUUmdz0xNjkmaD0xMTkmZml0PWNyb3AmY29ybmVyLXJhZGl1cz0xMA%3D%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 9. Atualização das informações do registro E250 - deve ser apresentado para discriminar os pagamentos realizados (Débitos especiais) ou a realizar, referentes à apuração do ICMS devido por Substituição Tributária (ICMS-ST) do período, por Unidade da Federação (UF).
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/52a68013-2456-4db9-8acf-689a00601879/ee42db83-e693-4d1a-9f17-1abf8623ebd7.png?crop=focalpoint&fit=crop&fp-x=0.6016&fp-y=0.9436&fp-z=2.8648&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=516&mark-y=545&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTYlMkMyREE3NUUmdz0xNjkmaD0xMTkmZml0PWNyb3AmY29ybmVyLXJhZGl1cz0xMA%3D%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 10. Atualização das informações do Relatório Coprodia - Detalhamento das informações de saídas por nota fiscal e produto realizada pelo cliente
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/0023f97b-ab9b-4f66-8dc5-cbf0a096c5cf/5ca0a666-660c-437f-b095-2683078f50fe.png?crop=focalpoint&fit=crop&fp-x=0.6818&fp-y=0.9436&fp-z=2.6261&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=403&mark-y=560&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTYlMkMyREE3NUUmdz0zOTQmaD0xMDkmZml0PWNyb3AmY29ybmVyLXJhZGl1cz0xMA%3D%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 11. Selecione T1_Apu_Rec - Resumo da apuração efetuada pelo cliente no registro E116
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/b4730902-a002-4f0c-9d41-dc69b4d5cb60/47d76aed-7458-44e5-b92b-2f02ebd7dae1.png?crop=focalpoint&fit=crop&fp-x=0.2916&fp-y=0.9436&fp-z=2.5927&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=467&mark-y=562&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTYlMkMyREE3NUUmdz0yNjcmaD0xMDgmZml0PWNyb3AmY29ybmVyLXJhZGl1cz0xMA%3D%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 12. Atualização das informações de T02_Resumo_CFOP - Resumo das informações prestadas pelo cliente no registro C190
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/eaf32d71-48e2-4dd4-b85a-cc74c0dc8315/5c180825-435d-4c56-be4a-7c6eae831d77.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 13. Selecione T03.1_Saídas - Nessa aba fazemos o confronto do ICMS Normal apurado pelo cliente em suas operações diárias por nota fiscal e produto vendidos, buscando identificar a conformidade tributária ideal e evitar autuações ou notificações fiscais por parte do ente estadual. 
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/6aa2faef-74c7-40d0-a399-3ddb6f1f78c2/1a058701-6aea-42d4-8c43-12c6bb83a6a7.png?crop=focalpoint&fit=crop&fp-x=0.4927&fp-y=0.9436&fp-z=2.5651&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=462&mark-y=563&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTYlMkMyREE3NUUmdz0yNzcmaD0xMDYmZml0PWNyb3AmY29ybmVyLXJhZGl1cz0xMA%3D%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 14. Exemplo de revisão do produto açúcar com as informações constante no relatório do cliente
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/e6b7b4c1-4adc-4ff0-ba8b-cc18644a8b5a/b6b56f8a-b5cd-4113-98b9-d2857d7dde95.png?crop=focalpoint&fit=crop&fp-x=0.5003&fp-y=0.5437&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=-4&mark-y=116&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTQlMkMyREE3NUUmdz0xMjA5Jmg9NTUxJmZpdD1jcm9wJmNvcm5lci1yYWRpdXM9MTA%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 15. Selecione o Relatório Cliente Coprodia, de onde é selecionada as informações fiscais por produto para que possa atualizar e confrontar com as análise efetuadas pela Prado
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/09da296f-3abf-4c4a-a9f8-d0ae3a7e6bc4/860be9eb-7335-4c77-a0d3-2961aaf3ffa4.png?crop=focalpoint&fit=crop&fp-x=0.6797&fp-y=0.9436&fp-z=2.6119&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=404&mark-y=560&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTYlMkMyREE3NUUmdz0zOTImaD0xMDgmZml0PWNyb3AmY29ybmVyLXJhZGl1cz0xMA%3D%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 16. Fazer filtro por produto para análise
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/7b6584d2-6dc5-4cb1-a996-e3debab90413/e5c58d4d-cfa1-4467-81fa-336dea709d71.png?crop=focalpoint&fit=crop&fp-x=0.8037&fp-y=0.6467&fp-z=3.0310&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=567&mark-y=328&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTYlMkMyREE3NUUmdz02NSZoPTY1JmZpdD1jcm9wJmNvcm5lci1yYWRpdXM9MTA%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 17. Pesquisar qual produto será analisado
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/f02dbbb9-892a-4c1d-b15c-0cece8f6654d/59edf28b-5956-4f5f-a3b5-4a73f6a01834.png?crop=focalpoint&fit=crop&fp-x=0.8766&fp-y=0.7756&fp-z=2.2689&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=540&mark-y=7&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTYlMkMyREE3NUUmdz02NDkmaD03MDcmZml0PWNyb3AmY29ybmVyLXJhZGl1cz0xMA%3D%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 18. Ex. ACUCAR CRISTAL ESP. DOCE DIA 10X2KG
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/3c4e1cd5-3510-4bbd-b2ce-7865db885ed3/b572ab84-62cf-431e-8fa7-5ae726070df7.png?crop=focalpoint&fit=crop&fp-x=0.8037&fp-y=0.7043&fp-z=3.2185&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=565&mark-y=326&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTYlMkMyREE3NUUmdz02OSZoPTY5JmZpdD1jcm9wJmNvcm5lci1yYWRpdXM9MTA%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 19. Ex. ACUCAR AVARIADO KG
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/d82cbbcb-1f3e-4de4-97f9-58746e26e6e3/5af53dd6-6397-43c3-ba35-b2ef44283a79.png?crop=focalpoint&fit=crop&fp-x=0.8037&fp-y=0.6640&fp-z=3.0310&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=567&mark-y=328&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTYlMkMyREE3NUUmdz02NSZoPTY1JmZpdD1jcm9wJmNvcm5lci1yYWRpdXM9MTA%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 20. ACUCAR CRISTAL ESP. DOCE DIA 30X1KG
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/d68564da-185f-4457-b6d6-79582b6c4fd9/b98640c0-7f04-4de0-9c82-1d62e900cf18.png?crop=focalpoint&fit=crop&fp-x=0.8037&fp-y=0.7445&fp-z=3.6979&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=560&mark-y=320&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTYlMkMyREE3NUUmdz04MCZoPTgwJmZpdD1jcm9wJmNvcm5lci1yYWRpdXM9MTA%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 21. Click on Aplicar
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/3cb4251e-4b55-4253-83c9-150a0d5d805a/c0599210-235f-4fb3-b18b-ef773766caff.png?crop=focalpoint&fit=crop&fp-x=0.8307&fp-y=0.9494&fp-z=4.0000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=388&mark-y=492&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTYlMkMyREE3NUUmdz00MjUmaD0xNjYmZml0PWNyb3AmY29ybmVyLXJhZGl1cz0xMA%3D%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 22. Selecione e copiar para colar na aba T03.1_Saídas
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/f1ebe6b7-48c4-41b9-b764-8380281fbf6d/bd32cf99-c55c-43ab-92bd-c8a0a6f99684.png?crop=focalpoint&fit=crop&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 23. Colar as informações selecionar na Aba T03.1_Saídas
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/355c5750-3d4b-4283-872b-47416f7a430a/2feee71a-91d1-4868-b0db-a114b43948ef.png?crop=focalpoint&fit=crop&fp-x=0.1244&fp-y=0.9436&fp-z=2.5651&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=245&mark-y=563&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTYlMkMyREE3NUUmdz0yNzcmaD0xMDYmZml0PWNyb3AmY29ybmVyLXJhZGl1cz0xMA%3D%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 24. Validações do dados copiados para identificar se as fórmulas na planilha de análise estão de acordo com as informações transcrita do relatório do cliente, visando verificar se há inconsistências 
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/26e209a2-eb47-4a35-8b97-a27fcedae1b9/steps/aa8144ae-d970-47e9-9ca1-829523a32a1f/1f01ccf0-d1cc-4315-a11c-af0053f9a906.png?crop=focalpoint&fit=crop&fp-x=0.4426&fp-y=0.7140&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n&mark-x=-747&mark-y=264&m64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL2JsYW5rLnBuZz9tYXNrPWNvcm5lcnMmYm9yZGVyPTQlMkMyREE3NUUmdz0yNTU3Jmg9NTAyJmZpdD1jcm9wJmNvcm5lci1yYWRpdXM9MTA%3D" class="img-screenshot" alt="Screenshot">
    </div>
</div>

<br/>
