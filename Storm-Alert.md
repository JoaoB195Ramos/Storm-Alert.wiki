O software StormAlert foi criado com o intuito de alertar a população sobre fortes chuvas, alagamentos e deslizamentos sobre regiões em todo o Brasil.

* Victor Costa Nova Alexandre
* Lucas Tonin Leite
* Pedro Henrique Novicov
* João Pedro Bianchini



![storm](https://i.imgur.com/o3N7eVD.png)

 ### Levantamento de Requisitos

*  Número do requisito;
*  Descrição;
*  Classificação;
*  Dependências;
*  Esforço;
*  Relevância;
*  Risco.


| Requisitos | Descrição | Classificação | Dependências | Esforço | Relevância | Risco |
| :--------: | :-------: | :-----------: | :----------: | :-----: | :--------: | :---: |
|    1       | O usuário poderá pesquisar por cidade e ou estados. | RF | Requisito não dependente. | Baixo | Alta | Baixo |
| 2          | O sistema deverá exibir gráficos e tabelas relevantes ao clima de sua região na tela inicial. | RNF | Requisito dependente de 3. | Médio | Alta | Baixo |
| 3          | O aplicativo deverá saber a localização da pessoa. | RNF | Requisito não dependente. | Baixo | Alta | Baixo |
| 4          | O sistema deverá notificar na tela sobre chance de chuva perigosa. | RNF | Requisito dependente de 3. | Baixo | Alta | Baixo |
| 5          | Sistema permite ao usuário um mapa de chuva do Brasil/região pesquisada. | RF | Requisito dependente de 1. | Médio | Média | Baixo |
| 6          | O usuário poderá customizar o alerta de perigo de chuva. | RF | Requisito dependente de 4. | Baixo | Baixa | Baixo |

### Diagrama de Classes

![calsses](https://i.imgur.com/NVBndtV.png)

### Diagrama de Sequência 

![seq](https://i.imgur.com/LRxZwtP.png)

### Especificação de caso de uso

| | |
| :-------- | :------- |
| identificador | UC01 | 
| Nome          | Criar conta no aplicativo |
| Atores        | Usuário |
| Sumário       | O usuário deve cadastrar no aplicativo e inserir ou ativar a localização | 
| Pré-condição  | O usuário deve baixar o aplicativo | 
| Pós-condição  | O usuário terá acesso aos alertas de riscos, assim como alertas personalizados. | 


### Fluxo Principal

| | |
| :-------- | :------- |
| Ações do Ator | Ações do Sistema| 
| 1. O usuário baixa o aplicativo  | 2. O aplicativo exibe opção de criar conta e/ou fazer login |
| 3. O usuário escolhe uma das opções  | 4. O sistema executa as opções e permite o acesso do usuário |
|  | 5. O sistema pergunta a localização do usuário | 
| 6. Usuário confirma | 7. O aplicativo armazena os dados, e exibe os alertas da região informada | 



### Fluxo Alternativo : Usuário não permite sua localização.

| | |
| :-------- | :------- |
| Ações do Ator | Ações do Sistema| 
| 6. Usuário não permite a localização  | 7. O sistema reconhece, porém irá exibir alertas de uma região mais ampla |


### Fluxo Alternativo : Usuário esqueceu as credenciais de login.

| | |
| :-------- | :------- |
| Ações do Ator | Ações do Sistema| 
| 3. Usuário possui uma conta, mas esqueceu a senha para login no aplicativo  | 3.1. O sistema reconhece, exibe uma opção de recuperar senha por e-mail cadastrado |
| 3.2. Usuário deve confirmar nova senha pelo e-mail | 3.3. Sistema atualiza o banco de dados e permite acesso novamente ao usuário e retorna ao passo 4 


### TG4-Testes.

| | | | | | 
| :--------: | :-------: | :-------: |:------:| :-----: | 
| Valores de Medição| Saída esperada| valor medido |Valor de medição >0| Saída esperada | 
| DOUBLE  | invalida| 2345678,9| 23,45| Ok| 
| CHAR |invalida| "defghij" | "defga"| invalida| 
| INT |OK| 234567 |2345 | invalida| 
| FLOAT |invalida| 2.34567 |2.345 | invalida| 