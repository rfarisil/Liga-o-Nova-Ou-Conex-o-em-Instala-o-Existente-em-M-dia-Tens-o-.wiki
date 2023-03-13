![cópia-banner-com logos](https://user-images.githubusercontent.com/124386955/217047565-a1d57d76-213f-4bda-ae65-3525348371dd.png)

## 1.2 Escolher Serviço 

*O frontend irá selecionar o serviço que deseja realizar, neste caso será alimentado o json com a informação: "cd_Classificacao": 1*

## 1.3 Deseja Realizar Orçamento Estimado?	 

*Após selecionar o tipo de atividade, terá um radio buton para escolher entre os tipos de orçamentos. Caso o projetista escolha Orçamento Estimado, será redirecionado a outro site [A DEFINIR]*

**Caso o projetista escolha Orçamento Conexão, seguirá para a etapa 1.4**

## 1.4 Escolher Entre Ligação Nova ou Conexão 

*Nesta etapa será necessário consultar o cep e número no endpoint (/api/instalação/endereço/{cep}/{numero}):*



![image](https://user-images.githubusercontent.com/124386955/222805685-2a917166-5482-4686-b782-7651980ffde0.png)

*Também o número prévio da atividade da atividade no endpoint (/api/criarprojeto/consultardadosprojetoprevio?numeroAtividadeProjetoPrevio={numeroAtividadeProjetoPrevio}):*

![image](https://user-images.githubusercontent.com/124386955/224704649-09877880-0034-46dc-a43a-cdedc7f900a3.png)

*E na sequência consulta o numero de instalação no endpoint (/api/instalacao/numero/{numeroInstalacao}):*

![image](https://user-images.githubusercontent.com/124386955/224704760-6a9fde03-4b6d-4c86-ba7e-cb2a5c58e2db.png)



## 1.5 Necessária Aprovação Prévia de Projeto?  

*No momento de validar aprovação prévia do projeto devemos validar os dados de medição que serão utilizados, no endpoint: (/api/criarprojeto/consultartipodemedicao?codigoPadrao={codigoPadrao}&tensaoMedicao={tensaoMedicao}&capacidadeTransformacao={capacidadeTransformacao})*

![image](https://user-images.githubusercontent.com/124386955/224704878-279b58a1-f43e-4e76-bfe5-c570e68c450c.png)



## 1.6 Informar Dados da Instalação 
*É necessário informar os dados de instalação para montagem do json que iremos criar o projeto*

## 1.7 Informar Dados do Cliente Box Dados do Cliente 

*Caso tenha sido consultado a UC na etapa 1.4 estas informações serão preenchidas automaticamente, caso ele não tenha preenchido nesta etapa devemos preencher os dados do cliente, seu local de instalação e o contato comercial, caso necessário*

*Iremos informar os dados do cliente, iniciando pelo endpoint (/api/parceironegocio/consultar/{documento}/{tipodocumento}) para validar o tipo de documento e se o mesmo está válido*

![image](https://user-images.githubusercontent.com/124386955/224705309-795a2c4e-a354-47e1-9ef4-350a05b7c710.png)

*Posteriormente iremos validar a atividade econômica no endpoint (/api/criarprojeto/consultaratividadeeconomica)*

![image](https://user-images.githubusercontent.com/124386955/224705416-8f73148f-02aa-4562-a4c2-c2ffd95b8412.png)

*E na sequência sua natureza jurídica no endpoint (/api/criarprojeto/consultarnaturezajuridica)*

![image](https://user-images.githubusercontent.com/124386955/224705527-5f3fad15-4bb5-4d16-a386-b34df5629958.png)


*Posteriormente iremos verificar o cep no endpoint (api/internal/getendereco/{cep})*


![image](https://user-images.githubusercontent.com/124386955/224705675-461a515e-0e0d-4e6b-9757-3228f3db1fc4.png)


## 1.8 Informar Dados de Carga 

*Nesta etapa será adicionado ao json os dados de carga.*

## 1.9 Informar Dados da Tarifa e Demanda 
*Necessário informar dados de tarifa e demanda para complemento do json*

## 1.10 Confirmar Envio do Pedido 

*Nesse momento será apresentado a tela para confirmação do pedido que irá realizar posts nos endpoints: (/api/criarProjeto/validarprojeto)*

![image](https://user-images.githubusercontent.com/124386955/224706066-51cb5c3d-6c6b-4b40-b34f-4b4e053bac68.png)

*Depois iremos bater no endpoint (/api/criarprojeto)*

*Ao retornar status 200 será realizado um post no endpoint ("/api/criarprojeto".)*


![image](https://user-images.githubusercontent.com/124386955/224706122-4de86ec1-4fc1-42b7-8092-16a7653de828.png)




### Clique para Expandir Lista JSON
<details><summary>Expandir</summary>
<p>


```
{
    "cd_Uc": 140,
    "Vl_Potencia_Gerador": 850,
    "cd_Classificacao": 1,
    "cd_Classe": 1,
    "id_Subclasse": 1,
    "dt_Art": "2022-07-06T18:39:35.497Z",
    "dt_Ligacao_Prevista": "2022-10-06T18:39:35.497Z",
    "in_Optante": "B",
    "ds_Titulo": "Teste criar projeto 60",
    "fg_Motor": 0,
    "fg_Disjuntor": 0,
    "fg_Optante": 1,
    "cd_Profissional_Responsavel": 359,
    "email_Profissional_Responsavel": "teste@teste.com",
    "in_Viabilidade": 1,
    "in_Ciente_Ence": "t",
    "in_Projeto": 0,
    "nr_Art": "785634527588736",
    "fg_Ligacao": false,
    "fg_Conexao": true,
    "cd_Uc_Vizinho": 0,
    "nr_Medidor_Vizinho": "987654",
    "cd_Categoria_Existente": 1,
    "cd_Categoria_Cadastrada": 1,
    "cd_Categoria_Escolhida": 1,
    "Vl_Carga_Total_Projetada": "75",
    "id_Finalidade_Uso": 1,
    "Cd_Tensao_Fornecimento" : 829,
    "Vl_Trafo" : 300,
    "Vl_Demanda" : 250,
    "contratoFornecimento": {
        "Cd_Opcao_Tarifaria" : 1
    },
    "enderecoInstalacao": {
        "nr_Cep": "14080470",
        "nm_Logradouro": "R VICENTE GOLFETO",
        "nm_Bairro": "JD NOVA ALIANCA",
        "nr_Imovel": "363",
        "ds_Localizacao": "U",
        "cd_Segmento": 5,
        "cd_Logradouro": 824038,
        "cd_Bairro": 69711,
        "cd_Municipio": 3543402,
        "ds_Latitude": "-10.10",
        "ds_Longitude": "-10.10",
        "ds_Referencia": "Ao lado de"
    },
    "enderecoCliente": {
        "nr_Cep": "14080470",
        "nm_Logradouro": "R VICENTE GOLFETO",
        "nm_Bairro": "JD NOVA ALIANCA",
        "nr_Imovel": "363",
        "ds_Localizacao": "U",
        "cd_Aer": "CAM001",
        "cd_Segmento": 5,
        "cd_Logradouro": 824038,
        "cd_Bairro": 69711,
        "cd_Municipio": 3543402,
        "ds_Latitude": "-10.10",
        "ds_Longitude": "-10.10"
    },
    "enderecoCorrespondencia": {
        "nr_Cep": "14080470",
        "nm_Logradouro": "R VICENTE GOLFETO",
        "nm_Bairro": "JD NOVA ALIANCA",
        "nr_Imovel": "363",
        "ds_Localizacao": "U",
        "cd_Aer": "CAM001",
        "cd_Segmento": 5,
        "cd_Logradouro": 824038,
        "cd_Bairro": 69711,
        "cd_Municipio": 3543402,
        "ds_Latitude": "-10.10",
        "ds_Longitude": "-10.10"
    },
    "analisePreviaProjeto": {
        "maisDeUmMedidor": false,
        "quantidadeMedidor": 0,
        "categoria": "string",
        "tensao": "string",
        "ramalSubterraneo": true,
        "medicaoPosteDist": true,
        "codigoClassificacao": 0,
        "necessariaAprovacaoPreviaProjeto": false,
        "possuiProjetoAprovado": true
    },
    "contatoComercial": {
        "nome": "JOSE",
        "sobrenome": "SILVA",
        "email": "teste@teste.com",
        "tipoPessoa": "1",
        "cargo": "teste",
        "cpf": "39876543256",
        "tipoDocumento": "2",
        "telefone": "3213133",
        "celular": "2323424",
        "contatos": [
            {
                "numeroTelefone": "87654345678",
                "tipoContato": "1"
            }
        ]
    },
    "projetoInformacoesAdicionais": {
        "latitude": "-11.11",
        "longitude": "-11.11",
        "cd_Fonte_Geradora": "2",
        "potencia_Gerador": "5",
        "carga_Atual": "5",
        "cd_Sistema_Compensacao": "01",
        "nr_Medidor_Vizinho": "987655",
        "fg_Necessita_Analise_Previa": false,
        "fg_Ligacao": false,
        "fg_Conexao": true,
        "fg_Autoriza_Entrega_Contrato_Fatura": true,
        "inscricaoEstadual": "4534534535",
        "inscricaoMunicipal": "356546",
        "fg_Altera_Carga_Consumo": true,
        "fg_Distancia_Rede_150_Metros": true,
        "cd_Categoria_Existente": 1,
        "cd_Categoria_Cadastrada": 1,
        "cd_Categoria_Escolhida": 1,
        "Id_Finalidade_Solic": 1,
        "Nm_Detalhes_Solicitacao": "Detalhe da Solicitação",
        "Cd_Operacao_Gerador": 1,
        "Cd_Tipo_Informacao_Desejada" : 1
  
    },
    "listaUnidadesAnexoG": [
        {
            "distribuicao_Energia": true,
            "vl_Distribuicao_Energia": 100,
            "cd_Uc": 3095668146,
            "nm_Beneficiario": "JOSE SILVA",
            "nr_Doc_Beneficiario": "65467365423",
            "ds_Endereco": "Rua Jose Silva, 99. Campinas - SP"
        }
    ],
    
    "formularioAnexoF": {
        "nm_Titular": "string",
        "nr_Cpf_Cnpj": "string",
        "nr_Uc": "string",
        "logradouro": "string",
        "nr_Logradouro": "string",
        "nm_Bairro": "string",
        "nr_Cep": "string",
        "nm_Municipio": "string",
        "sg_Uf": "RS",
        "latitude": "string",
        "longitude": "string",
        "nr_Telefone": "string",
        "email": "string",
        "nm_Usina": "string",
        "outorga_Registro": true,
        "ceg": "string",
        "tp_Ato_Outorga_Registro": "string",
        "nr_Ato_Outorga_Registro": "string",
        "dt_Ato_Outorga_Registro": "2022-09-06T18:39:35.501Z",
        "padrao_Entrada": "string",
        "tipo_Atendimento": "string",
        "nr_Fases_Instalacao": "string",
        "cabos": "string",
        "cx_Medicao": "string",
        "demanda_Disponibilizada": "string",
        "carga_Instalada": "string",
        "disjuntor": 0,
        "inversores": [
            {
                "cd_Anexo_F": 0,
                "qtd_Total": 0,
                "fabricante": "string",
                "modelo": "string",
                "conexao": "string",
                "potencia_Nominal": 0
            }
        ],
        "modulos": [
            {
                "cd_Anexo_F": 0,
                "qtd_Total": 0,
                "fabricante": "string",
                "modelo": "string",
                "potencia_Pico": 0
            }
        ]
    },
     "cliente": {
          "tipoPessoa": 2,
          "nomeCompletoCliente": "Jose Silva",
          "nomeCliente": "Jose",
          "sobrenomeCliente": "Silva",
          "cpf": "84763525678",
          "cnpj": "15616554156",
          "dataNascimento": "1990-09-06T18:39:35.502Z",
          "telefone": "19983765345",
          "celular": "19998376546",
          "email": "teste@teste.com",
          "clienteNumeroPN": "715245676",
          "rg" : "123456"
      },
        "testemunhas": [
      {
        "documento": "650.505.420-06",
        "dtNascimento": "01/03/1961",
        "email": "analu_galvao@digen.com.br",
        "nome": "Analu Laís ",
        "sobrenome": "Francisca Galvão",
        "telefone": "6825681963",
        "celular": "68998256461"
      },
      {
        "documento": "955.512.510-47",
        "dtNascimento": "04/02/1966",
        "email": "cristiane_viana@belaggiovini.com.br",
        "nome": "Cristiane Marli ",
        "sobrenome": "Aurora Viana",
        "telefone": "6528774209",
        "celular": "65983873886"
      }
    ],
    "instalacaoSap": {
     "tensaoFornecimento": "380",
    "parceiroNegocio": {
        "possuiDebito": false
    },
    "situacao": {
        "extSituacaoId": 1
    }
  }
  }

```

</p>
</details>







## 1.11 Anexar Arquivos 

*Nesta etapa devemos anexar os arquivos (/api/arquivos/salvararquivo) solicitados na EF, conforme os prints*

![image](https://user-images.githubusercontent.com/124386955/224706966-435adb82-c4f1-4992-9844-297f6d51c199.png)
![image](https://user-images.githubusercontent.com/124386955/224706999-1c608e0b-a049-4a45-9db7-fdb28be14763.png)
![image](https://user-images.githubusercontent.com/124386955/224707026-d76845a3-e1d4-464e-b4c7-2380dde8d29b.png)
![image](https://user-images.githubusercontent.com/124386955/224707044-b1747a73-4c62-47c7-9d91-d31cdf95c2cd.png)
![image](https://user-images.githubusercontent.com/124386955/224707062-e20dda5d-6e28-49bf-8c93-853a224f4614.png)
![image](https://user-images.githubusercontent.com/124386955/224707082-7c2d58a9-487b-46b7-adf9-d7dced18eca1.png)
![image](https://user-images.githubusercontent.com/124386955/224707104-e85d853b-a1f7-4bca-81ea-97d675547b9e.png)
![image](https://user-images.githubusercontent.com/124386955/224707121-8e5ccb62-1a88-4ab0-8e20-2aec39dc272c.png)
![image](https://user-images.githubusercontent.com/124386955/224707138-6fa48a1e-4f81-4aa1-b1dd-80d6ab2e45e8.png)

*Após os anexos serem adicionados, devemos finalizar o projeto no endpoint (/api/finalizarprojeto?codigoProjeto={codigoProjeto})*






🔎
#### [ESPECIFICAÇÃO FUNCIONAL](https://everisgroup.sharepoint.com/sites/CPFL-ProjetoModernizaoPP/Documentos%20compartidos/Forms/AllItems.aspx?ct=1674129895118&or=Teams%2DHL&ga=1&noAuthRedirect=1&OR=Teams%2DHL&CT=1675966514137&clickparams=eyJBcHBOYW1lIjoiVGVhbXMtRGVza3RvcCIsIkFwcFZlcnNpb24iOiIyNy8yMzAxMDEwMDkxMyIsIkhhc0ZlZGVyYXRlZFVzZXIiOmZhbHNlfQ%3D%3D&id=%2Fsites%2FCPFL%2DProjetoModernizaoPP%2FDocumentos%20compartidos%2FGeneral%2F3%20%2D%20Execu%C3%A7%C3%A3o%2F1%20%2D%20Funcional%2F01%2C%2002%2C%2003%2C%2010%2C%2018%20e%2021%20%2D%20Colocar%20o%20Nome%20aqui&viewid=2f393e46%2Dbc93%2D424d%2D81ed%2Da26e5ea5fd2c)