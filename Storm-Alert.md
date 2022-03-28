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

