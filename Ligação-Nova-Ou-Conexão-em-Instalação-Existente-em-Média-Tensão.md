![cópia-banner-com logos](https://user-images.githubusercontent.com/124386955/217047565-a1d57d76-213f-4bda-ae65-3525348371dd.png)

## 1.2 Escolher Serviço 

*O frontend irá selecionar o serviço que deseja realizar, neste caso será alimentado o json com a informação: "cd_Classificacao": 1*

## 1.3 Deseja Realizar Orçamento Estimado?	 

*Após selecionar o tipo de atividade, terá um radio buton para escolher entre os tipos de orçamentos. Caso o projetista escolha Orçamento Estimado, será redirecionado a outro site [A DEFINIR]*

**Caso o projetista escolha Orçamento Conexão, seguirá para a etapa 1.4**

## 1.4 Escolher Entre Ligação Nova ou Conexão 

*Nessa etapa podemos consultar um número de instalação existente nos endpoints (/api/instalação/numero/{numeroInstalacao}) e posteriormente no endpoint (/api/instalação/endereço/{cep}/{numero}) ou informaremos o endereço de instalação para ser adicionado ao nosso json principal (opção escolhida) na etapa 1.6 do fluxo sendo adicionado no parâmetro “enderecoInstalacao”. Segue print caso escolha consultar por número de instalação*



![image](https://user-images.githubusercontent.com/124386955/222805685-2a917166-5482-4686-b782-7651980ffde0.png)
*Segue print da consulta do cep e número:*

![image](https://user-images.githubusercontent.com/124386955/222805763-ac76615e-f7a5-478c-b821-c8be6739122e.png)


## 1.5 Necessária Aprovação Prévia de Projeto?  

***************

## 1.6 Informar Dados da Instalação 
*citado na etapa 1.4*

## 1.7 Informar Dados do Cliente Box Dados do Cliente 

*Caso tenha sido consultado a UC na etapa 1.4 estas informações serão preenchidas automaticamente, caso ele não tenha preenchido nesta etapa devemos preencher os dados do cliente, seu local de instalação e o contato comercial, caso necessário*

## 1.8 Informar Dados de Carga 

*Nesta etapa será adicionado ao json os dados de carga.*

## 1.9 Informar Dados da Tarifa e Demanda 
*Nesta etapa será adicionado ao json os dados da tarifa e demanda.*

## 1.10 Confirmar Envio do Pedido 

### Clique para Expandir Lista JSON
<details><summary>Expandir</summary>
<p>


```
Adicionar JSON AQUI!!

```

</p>
</details>


*Será mostrado uma tela de confirmação dos dados para o usuários, após a confirmação será realizado um post no endpoint ("/api/criarProjeto/validarprojeto")*

![image](https://user-images.githubusercontent.com/124386955/222806918-b1cbcab0-cb42-4c45-b875-2b14f36bd89c.png)

*Ao retornar status 200 será realizado um post no endpoint ("/api/criarprojeto".)*


**FALTANDO PRINT**

## 1.11 Anexar Arquivos 

*Nesta etapa devemos anexar os arquivos (/api/arquivos/salvararquivo) solicitados na EF, conforme os prints*





🔎
#### [ESPECIFICAÇÃO FUNCIONAL](https://everisgroup.sharepoint.com/sites/CPFL-ProjetoModernizaoPP/Documentos%20compartidos/Forms/AllItems.aspx?ct=1674129895118&or=Teams%2DHL&ga=1&noAuthRedirect=1&OR=Teams%2DHL&CT=1675966514137&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiIyNy8yMzAxMDEwMDkxMyIsIkhhc0ZlZGVyYXRlZFVzZXIiOmZhbHNlfQ%3D%3D&id=%2Fsites%2FCPFL%2DProjetoModernizaoPP%2FDocumentos%20compartidos%2FGeneral%2F3%20%2D%20Execu%C3%A7%C3%A3o%2F1%20%2D%20Funcional%2F01%2C%2002%2C%2003%2C%2010%2C%2018%20e%2021%20%2D%20Colocar%20o%20Nome%20aqui&viewid=2f393e46%2Dbc93%2D424d%2D81ed%2Da26e5ea5fd2c)