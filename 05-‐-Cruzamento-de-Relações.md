# Unindo a tabela de clientes com a tabela de pediso

* quero saber quais foram os clientes que realizaram os pedidos
* join --> juntar tabelas

# Revisão sobre os "joins"(revisar depois os outros joins)

* Haverão alguns exemplos que são de outras projetos para explicar os joins

## JOIN

* JOIN --> unir tabelas a partir de uma coluna em comum
* geralmente unir a primary key com uma foreign key

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/b4e5cdec-daec-4667-bfd5-956539a4c5b1)

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/443a59e9-08d4-4160-9c60-b6bf10d36cb6)

## INNER JOIN

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/efaf6965-1eeb-43d1-989b-c39da2cd9e4d)


* inner join --> o campo que eu vou utilizar como chave entre as tabelas tem que estar nas duas relações , ou seja , precisamo da coluna  nas duas tabelas para fazer essa ligação
* ele basicamente só trás os dados que estão em ambas as tabelas, o dados em comum das duas tabelas

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/03fc9c0e-c2f3-4898-893c-21a856a56061)

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/a4c4ad7f-f54e-44ef-94ab-c32d195199ba)

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/a8705c04-cb7b-4268-bb57-7185b8ce90ba)

* a gente pode fazer o esquema de apenas pegar algumas colunas de um e algumas colunas da outra relação
* nesse caso vou pegar todas de uma e apenas uma coluna da outra

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/dfab9e47-bf85-41a9-b346-4db6979c17c5)

* eu posso pegar quais colunas eu quiser

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/3619a1e4-4339-4b00-ba36-62ad40f1c47b)

## LEFT JOIN

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/44741ae1-20ad-402e-aec3-17826611d004)

* ele trás todos os dados da tabela da esquerda porém os da direita não precisa ter

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/470b172b-1c24-48f1-8433-dae9dac4e44f)

* nesse caso a tabela film é da esquerda e a tabela language é da direita
* OU seja, pode haver registros onde a filme ,porém não há idioma("name" = NUll), MAS , não pode haver registros onde não tenha não tenha filme
* o da esquerda não poder ser null em hipótese alguma

## RIGHT JOIN

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/f0c5bc0e-0e19-4386-8360-2a83cd6935b9)


* ele tras dados da tabela da direita porém os dados da tabela da esquerda não precisam ter

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/994c0d7d-fd91-441a-acfd-96630c8642a9)

* cara resumindo pode haver registros de filme ("title" = null) , MAS, não pode haver registros com o idioma null
* a tabela da esquerda pode ter dados null, mas a da direita não pode
* um exemplo disso:

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/eb2a47ea-33e5-403f-991f-b7da8ca81abd)

* e se eu tacar "left join" esses dados null nem vão aparecer na consulta porque não pode ter dados vazios desse lado

## FULL OUTER JOIN

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/3fba1593-a53c-422e-83f5-c4e324459d5d)

* Retornar todos os registro das relações mesmo se o lado direito ou esquerdo tiver null 

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/1eff5508-8b76-4eed-bb62-47982d5e5839)



# Resolvendo ambiguidade

* as vezes as a gente vai unir informações só que da problema porque aquela coluna está nas duas tabelas e da problema 
* o que devemos fazer é selecionar de qual tabela é essa coluna

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/2f8e917f-5db3-409f-af60-a68807df5241)

* o store_id está nos dois

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/3bb1ee7d-f91f-464a-9940-17e6dd64fdff)


# Join em múltiplas tabelas

* eu tenho 3 tabelas e preciso e só vou pegar de duas, porém existe uma tabela que conecta as duas

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/8bfb30e4-8ade-4f94-b689-c11c5c9bc0eb)

* vou usar 2 joins nesse caso, pois o film e category não estão conectados diretamente

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/de4b4d32-a0e4-4ba0-983c-0140d9dc0389)

# Abreviando nomes

* use o "AS"

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/05e14eb0-9a25-40e9-b370-a1d8476ee5d2)

# USING

* ao inves de usar o on, podemos usar o USING

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/aa02e2bd-4f3d-485c-80e9-396ad361e5ec)

# LIKE

* é uma forma de você consegui uma string específica da tabela

* ao invés de usar o "=" , voce usa o "LIKE"

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/9c1386c7-f75e-4059-81cb-19aaa3ea0561)

# GROUP BY

* nesse caso vamos usar o group by para unir as quantidades 
* perceba que eu nomeia a coluna quantidade a partir do count do name
![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/df7669e5-6f10-4a6c-8608-95e4ba34d8eb)

* exemplo( quero saber a quantidade de cidades por país)

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/69d30cb1-d316-49df-a696-61cc2d0f2137)




