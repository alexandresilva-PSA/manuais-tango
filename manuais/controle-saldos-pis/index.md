---
layout: manual
title: 1.6.Controle de Saldos PIS_COFINS_IPI
versao: '1.0'
toc:
- id: secao-1
  title: Etapa 1. Composição dos saldos passíveis de ressarcimento
  items: []
- id: secao-2
  title: '[Windows Explorer](tango-step-app://Windows Explorer)'
  items:
  - id: secao-2-1
    title: 1. Acessar a EFD Contribuições retificadora em excel na pasta do cliente
  - id: secao-2-2
    title: 2. Segurar Ctrl e clicar na seta para direita para levar até a última aba;
  - id: secao-2-3
    title: 3. Clicar na aba "1100" que se refere ao controle dos créditos do PIS;
  - id: secao-2-4
    title: 4. No campo "COD_CRED" filtrar todos os créditos que possuem o código 201
  - id: secao-2-5
    title: 5. E por fim, tem-se o saldo a ser ressarcido.
  - id: secao-2-6
    title: 6. Fazer PER no e-CAC
  - id: secao-2-7
    title: 7. Preencher planilha de controle do PER/DCOMP
  - id: secao-2-8
    title: 8. Fazer DCOMP no e-CAC
  - id: secao-2-9
    title: 9. Preencher planilha de controle do PER/DCOMP
---

## Etapa 1. Composição dos saldos passíveis de ressarcimento
Após o abatimento dos créditos com os débitos, o **saldo de crédito disponível** em determinado período, identificado nos **registros M105/505**, passa a ser **controlado nos registros 1100/1500** da **EFD Contribuições**. Esses saldos podem ser **utilizados nas apurações seguintes** para compensar novos débitos.

Caso a empresa apresente **saldo acumulado de PIS e Cofins** em um período específico, poderá **acessar o PER/DCOMP Web** por meio do **e-CAC** e **solicitar o ressarcimento** dos valores, **observados os limites e condições previstos em lei**.




***




## [Windows Explorer](tango-step-app://Windows Explorer)


### 1. Acessar a EFD Contribuições retificadora em excel na pasta do cliente
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/e2eeab6d-2ab7-4423-aaf3-4df0cb7f3b3b/steps/78a9b9bc-4503-437b-8d67-7e1359eebbec/825c83b0-b528-4e25-ba8d-a1ccd542bfbb.jpg?q=100&crop=focalpoint&fit=crop&fp-x=0.5482&fp-y=0.4129&fp-z=2.0000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 2. Segurar Ctrl e clicar na seta para direita para levar até a última aba;
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/e2eeab6d-2ab7-4423-aaf3-4df0cb7f3b3b/steps/59862dca-ace2-4855-a3ac-e2185ecc2592/51536eea-44d4-499e-8597-47c17a0825ca.jpg?q=100&crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 3. Clicar na aba "1100" que se refere ao controle dos créditos do PIS;
<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/e2eeab6d-2ab7-4423-aaf3-4df0cb7f3b3b/steps/b25e1bd1-c9bf-4f4d-9ec1-ca63fa4b6d71/7ea4f3d7-4d2d-4a5d-9c79-b91eba0725ec.jpg?q=100&crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 4. No campo "COD_CRED" filtrar todos os créditos que possuem o código 201

Nesta etapa, deverão selecionar todos os códigos que são passíveis de ressarcimento. Sendo:

CÓDIGOS VINCULADOS À RECEITA NÃO TRIBUTADA NO MERCADO INTERNO - Grupo 200  
201, 202, 203, 204, 205, 206, 207 e 208

CÓDIGOS VINCULADOS À RECEITA DE EXPORTAÇÃO - Grupo 300

301, 302, 303, 304, 305, 306, 307 e 308

<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/e2eeab6d-2ab7-4423-aaf3-4df0cb7f3b3b/steps/e42093cf-b166-4fc4-b3e6-40c147f2a29f/e5b03e45-758c-4d20-a555-85b05a99ec78.jpg?q=100&crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 5. E por fim, tem-se o saldo a ser ressarcido.

O valor a ser ressarcido é a soma dos valores dos códigos que são passíveis de ressarcimento (conforme demonstrado na imagem abaixo).

<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/e2eeab6d-2ab7-4423-aaf3-4df0cb7f3b3b/steps/e297f2a5-6988-4c28-ad5f-04023d4de8b7/e1f9d25e-9c43-4c57-a8b5-21d6a49f3b28.jpg?q=100&crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 6. Fazer PER no e-CAC

Após verificar os créditos passíveis de ressarcimento, acessamos o e-CAC e r**ealizamos o pedido de ressarcimento.**



### 7. Preencher planilha de controle do PER/DCOMP

Preencher os dados dos pedidos de ressarcimento na sheet "PER".

<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/e2eeab6d-2ab7-4423-aaf3-4df0cb7f3b3b/steps/a40efc3b-693d-4024-9968-e0b990a67870/a2f99cbe-c797-4091-929d-4b02aaaf52f4.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>


### 8. Fazer DCOMP no e-CAC

Caso o cliente deseje compensar débitos com os valores dos pedidos de ressarcimento, acessamos o e-CAC e r**ealizamos o pedido de compensação.**



### 9. Preencher planilha de controle do PER/DCOMP

Preencher os dados dos **pedidos de compensação** na sheet "DCOMP".

<div class="img-container">
    <div class="img-wrapper">
        <img src="https://images.tango.us/workflows/e2eeab6d-2ab7-4423-aaf3-4df0cb7f3b3b/steps/63ffabef-f247-45c9-9002-759030fb2d03/4d17a3a1-2c17-4675-a834-ba67dbbb2f49.png?crop=focalpoint&fit=crop&fp-x=0.5000&fp-y=0.5000&w=1200&border=2%2CF4F2F7&border-radius=8%2C8%2C8%2C8&border-radius-inner=8%2C8%2C8%2C8&blend-align=bottom&blend-mode=normal&blend-x=0&blend-w=1200&blend64=aHR0cHM6Ly9pbWFnZXMudGFuZ28udXMvc3RhdGljL21hZGUtd2l0aC10YW5nby13YXRlcm1hcmstdjIucG5n" class="img-screenshot" alt="Screenshot">
    </div>
</div>

<br/>
