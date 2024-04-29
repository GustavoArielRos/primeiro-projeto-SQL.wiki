# Comandos

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/e1f7e4f1-3fae-42bf-ad3c-fa12c712fb87)

* tem que identificar quais tabelas se relacionan,através de suas colunas, aquela parada de chave primária e chave estrangeira

* Isso aqui mostra os 5 primeiros registro da relação(tabela)

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/6adaabb8-5ea4-4350-8278-abaed7f13de1)

* a gente faz isso com todas as relações para ver conexões de colunas para as tabela se comunicarem

# Criando tabela

* vamos criar uma tabela de cliente a partir da tabela cliente que temos nos dados
* estamos fazendo isso porque queremos uma relação melhor
* O NVARCHAR é um tipo multibyte para armazenar textos [Unicode](https://pt.stackoverflow.com/q/156951/101).
* Unicode é um padrão que permite aos computadores representar e manipular, de forma consistente, texto de qualquer sistema de escrita existente.
* as vezes o dado pode vir de maneira não convencional 

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/6aac2070-3f7e-42c6-bc46-caa7302aaada)


* a tabela ta vazia por enquanto precisamos fazer que essa tabela receba os dados da original

# Transferindo dados de uma tabela para outra

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/72bd8069-669c-4805-a4e6-fc4f5f923c08)

* isso porque eu criei a tabela com as colunas na ordem certa, caso estivesse na ordem errada eu teria que colocar o nome delas nesse "código"
* agora a relação criada está com os dados da outra relação

* vou fazer isso para todas as tabelas

# Problemas em fazer a tabela de produção

* a tabelas com colunas do tipo data que não tem informação, devemos colocar null nelas

![image](https://github.com/GustavoArielRos/primeiro-projeto-SQL/assets/101509337/c0ac8de0-9bd4-4863-95d2-37cb11fe26ba)

* "set" pro campo 

* tem que fazer para todas as tabelas

* char() --> quando você sabe quantos caracteres vão ter no caso de sigla de estado sempre serão 2 , logo vai ser char(2)



