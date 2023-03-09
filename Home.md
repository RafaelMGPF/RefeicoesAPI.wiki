__## Bem-vindo à Wiki do Projeto "Refeições API"!__

A API tem por objetivo disponibilizar informações sobre os negócios da rede de restaurantes 'Rafa's Food' para empresas parceiras interessadas nessas informações. Em respeito à Legislação Brasileira de Proteção de Dados, todos os clientes, ao serem cadastrados na plataforma, precisam dar aval para o compartilhamento das informações, de forma que sejam evitados embaraços jurídicos.

1. Informações do negócio que são disponibilizadas

* Sobre os clientes

MÉTODO GET - ENDPOINT 'https://refeicoesdorafatesteapi20230309031824.azurewebsites.net/Cliente'

Por meio desse Endpoint, é retornada em formato Json a lista com todos os clientes da rede e seus respectivos endereços. As informações relacionadas aos clientes, além daquelas de residência, são: Cpf, Nome Completo, Whatsapp e Email. O Cpf é usado como identificador principal para todos os clientes. Usando o Postman no teste da API, temos uma visão mais clara acerca dos dados recebidos:

![image](https://user-images.githubusercontent.com/127382489/224045720-1a048850-bd87-4d19-97b0-e361eb0fdb5f.png)




