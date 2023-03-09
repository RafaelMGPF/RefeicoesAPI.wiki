__## Bem-vindo à Wiki do Projeto "Refeições API"!__

A API tem por objetivo disponibilizar informações sobre os negócios da rede de restaurantes 'Rafa's Food' para empresas parceiras interessadas nessas informações. Em respeito à Legislação Brasileira de Proteção de Dados, todos os clientes, ao serem cadastrados na plataforma, precisam dar aval para o compartilhamento das informações, de forma que sejam evitados embaraços jurídicos.

1. Informações do negócio que são disponibilizadas

* Sobre os clientes

MÉTODO GET - ENDPOINT 'https://refeicoesdorafatesteapi20230309031824.azurewebsites.net/Cliente'

Por meio desse Endpoint, é retornada em formato Json a lista com todos os clientes da rede e seus respectivos endereços. As informações relacionadas aos clientes, além daquelas de residência, são: Cpf, Nome Completo, Whatsapp e Email. O Cpf é usado como identificador principal para todos os clientes. Usando o Postman no teste da API, temos uma visão mais clara acerca dos dados recebidos:

![image](https://user-images.githubusercontent.com/127382489/224045720-1a048850-bd87-4d19-97b0-e361eb0fdb5f.png)

* Sobre as opções de refeição servidas na rede.

MÉTODO GET - ENDPOINT 'https://refeicoesdorafatesteapi20230309031824.azurewebsites.net/Refeicao'

São disponibilizadas nesse Endpoint informações acerca das opções de prato que constam no cardápio da rede atualmente. Observe o identificador de cada refeição, dado que esse identificador será usado em alguns métodos que manipulam os pedidos dos clientes. As informações trazidas no formato Json são: identificador do prato, nome do prato, preço, proteína e acompanhamento.

![image](https://user-images.githubusercontent.com/127382489/224048309-fb6bf74d-3a97-4bf4-acfc-711e3bf230b8.png)

* Sobre os pedidos:

MÉTODO GET - ENDPOINT 'https://refeicoesdorafatesteapi20230309031824.azurewebsites.net/Pedido'

Nesse Endpoint, temos as informações sobre os pedidos feitos, entre aqueles já concluídos ou em andamento. Todo pedido pertence, obrigatoriamente, a um único cliente cadastrado na plataforma, identificado pelo 'cpfCliente' no Json. Ainda, todo pedido precisa conter, necessariamente, uma das refeições disponibilizadas no cardápio.

![image](https://user-images.githubusercontent.com/127382489/224049683-da8403b6-0df2-48a4-9696-457221c5efc8.png)

2. Manipulação dos dados de negócio

* Exclusão de clientes no Banco de Dados

MÉTODO DELETE - ENDPOINT 'https://refeicoesdorafatesteapi20230309031824.azurewebsites.net/Cliente?Cpf={coloque aqui o cpf do cliente a ser removidoo}'

Por meio do método Delete, no Endpoint descrito acima e usando o cpf do cliente que deve ser removido como parâmetro de query string na url, iremos remover da Base o cliente correspondente. A inexistência de um cliente com o Cpf informado será marcada pelo código de resposta 500 no servidor.

* Exclusão de pedidos 

MÉTODO DELETE - ENDPOINT 'https://refeicoesdorafatesteapi20230309031824.azurewebsites.net/Refeicao?Cpf={coloque aqui o ID do pedido a ser removido}'
