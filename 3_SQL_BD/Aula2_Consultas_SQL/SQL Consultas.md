# SQL Consultas

&#x09;

1\. Consultas com limites

&#x09;SELECT colunas FROM tabela

&#x09;LIMIT número;

2\. Pula um número definido de registros

&#x09;SELECT \* FROM clientes

&#x09;LIMIT 10 OFFSET 10;

3\. Filtros de partes de textos (string)

&#x09;select \* from Colaboradores

&#x09;Where nome LIKE 'isadora%' - Final

&#x09;where curso like '%realizar%' - Meio da string

4\. Operadores lógicos

&#x09;AND - Ambas as condições são verdadeiras

&#x09;OR - Uma das condições atendem aos requisitos

&#x09;IN - Seleciona todas as condições de um grupo escolhido

&#x09;NOT IN exclui a o grupo do resultado.

&#x09;Diversos operadores

&#x09;	select \* from Treinamento

&#x09;	where (curso like 'O direito%'AND instituicao = 'da Rocha')

&#x09;	or (curso like 'O conforto%' AND instituicao = 'das Neves')

5\. Funções de Agregações

&#x09;1. Valor máximos: select mes, MAX(faturamento\_bruto) from faturamento

&#x09;2. Valor Mínimo: select mes, MIN(faturamento\_bruto) from faturamento

&#x09;3. Soma de volores:

&#x09;	select SUM(numero\_novos\_clientes) As 'Novos Clientes 2023' from faturamento

&#x09;	WHERE mes like '%2023';

&#x09;4. Média: select AVG(despesas) AS 'Média de Despesas' from faturamento

&#x09;5. Contagem de valores

&#x09;	select COUNT(\*) As 'Pessoas Desempregadas' from HistoricoEmprego

&#x09;	where datatermino notNull;

&#x09;6. Agrupação: OBS: A clausura Where não funciona

&#x09;	select parentesco from Dependentes

&#x09;	GROUP by parentesco

&#x09;	select parentesco, COUNT(\*)from Dependentes

&#x09;	GROUP by parentesco;

&#x09;	select instituicao, count(curso)

&#x09;	from Treinamento

&#x09;	GROUP by instituicao;

&#x09;	Agrupação com Having:

&#x09;		select instituicao, count(curso)

&#x09;		from Treinamento

&#x09;		GROUP by instituicao

&#x09;		HAVING count(curso) > 2;

&#x09;	DESC - ordem decrescente após ORDER BY

&#x09;7. Funções de Strings Texto

&#x09;	1. LENGTH:

&#x09;		select nome, LENGTH(cpf) qtd

&#x09;		FROM Colaboradores

&#x09;		WHERE qtd = 11;



&#x09;		select count(\*), LENGTH(cpf) qtd

&#x09;		from Colaboradores

&#x09;		where qtd = 11;

&#x09;	2. Contatenar texto e dados

&#x09;		select ('A pessoa colaboradora ' || nome || 'de CPF '

&#x20;       		|| cpf || 'possui o seguinte emdereço: ' || endereco) as texto

&#x20;       		From Colaboradores;

&#x09;	3. UPPER - Deixa as letras maiúsculas

&#x09;	4. LOWER - Deixa as letras minúsculas

&#x09;	5. TRIM - Remove os espaços dos textos:   SELECT TRIM(nome) FROM tabela;

&#x09;	6. INSTR - Retorna a posição de substring:   SELECT INSTR(descricao, 'abc') 			FROM tabela;

&#x09;	7. REPLACE - Substitui todas as ocorrências de uma substring:   SELECT 				REPLACE(saudacao, 'hello', 'hi') FROM tabela;

&#x09;	8. SUBSTR - Extrai uma parte da um string:   SELECT SUBSTR(comentario, 1, 5) 			FROM tabela;

&#x09;8. Funções específica para  Data

&#x09;	1. STRFTIME: Troca o formato original dos valores de formato tempo

&#x09;		select id\_colaborador, STRFTIME('%Y/%m', datainicio)

&#x09;		FROM Licencas

&#x09;	2. Intervalo de tempo entre duas colunas do tipo data

&#x09;		select id\_colaborador, JULIANDAY(datatermino) - 					JULIANDAY(datacontratacao)

&#x09;		from HistoricoEmprego

&#x09;		where datatermino is NOT NULL;

&#x09;	3. DATE - Data atual - SELECT DATE('now');

&#x09;	4. TIME - Extrai a data de um valor data -   SELECT TIME('now');

&#x09;	5. DATETIME - Retorna a data e a hora -   SELECT DATETIME('now');

&#x09;		  SELECT DATETIME('now', '+1 year'); - adiciona 1 ano à data

&#x09;	6.  CURRENT\_TIMESTAMP:   SELECT CURRENT\_TIMESTAMP; equivalente a DATETIME ('now')

&#x09;9. Funções com dados numéricos

&#x09;	1. Arredondamento ROUND: select AVG(faturamento\_bruto), 							ROUND(AVG(faturamento\_bruto), 2)

&#x09;				from faturamento;

&#x09;		1. Inteiro maior: select CEIL(faturamento\_bruto), CEIL(despesas) from 				faturamento;

&#x09;		2. Inteiro menor: select FLOOR(faturamento\_bruto), FLOOR(despesas) 				from faturamento;

&#x09;	2. Potência: - SELECT POWER(2, 3);

&#x09;	3. Raiz Quadrada: - SELECT SQRT(16);

&#x09;	4. Gerador de números aletórios: -  SELECT RANDOM();

&#x09;	5. Absoluto/Módulo -   SELECT ABS(-5);

&#x09;	6. Conveção de Nº ou String para Hexadecimal: -   SELECT HEX('hello');

&#x09;10. Funções de Conversão

&#x09;	1. CAST - Converte um tipo de texto para outro formato

&#x09;		select ('O faturaento bruto médio foi' || CAST 						(ROUND(AVG(faturamento\_bruto),2) As TEXT)) 

&#x09;		from faturamento;

&#x09;	2. CONVERT - Compatíveis com SQL Server e MySQL

&#x09;		CONVERT(tipo, expressao \[, estilo])

&#x09;	3. TO\_NUMBER, TO\_CHAR, TO\_DATE (Funções específicas do Oracle)

&#x09;		TO\_NUMBER(string \[, formato \[, 'nlsparam']]), TO\_CHAR(valor \[, 				formato \[, 'nlsparam']]), TO\_DATE(string \[, formato \[, 'nlsparam']])

&#x09;	4. PARSE, TRY\_PARSE, TRY\_CONVERT (SQL Server)

&#x09;		PARSE(string AS tipo USING cultura), TRY\_PARSE(string AS tipo USING 			cultura), TRY\_CONVERT(tipo, expressao \[, estilo])

&#x09;	5. STR\_TO\_DATE (MySQL)

&#x09;		STR\_TO\_DATE(string, formato)

&#x09;	6. TO\_NUMBER, TO\_CHAR (PostgreSQL)

&#x09;		TO\_NUMBER(string, formato), TO\_CHAR(valor, formato)

&#x09;11. CASE - Cria condições para uma pesquisa ao criar uma nova coluna 

&#x09;	select id\_colaborador, cargo, salario, 

&#x09;	CASE 

&#x09;	When salario < 3000 THEN 'Baixo'

&#x09;	When salario BETWEEN 3000 and 6000 THEN ' Médio' 

&#x09;	else 'Alto'

&#x09;	end as Categoria\_Salário

&#x09;	from HistoricoEmprego

&#x09;12. RENAME - Renomear uma tabela, coluna

&#x09;	alter table HistoricoEmprego RENAME to CargosColaboradores; 

&#x09;13. Outros comandos

&#x09;ISNULL - os números que estão nulos

&#x09;NOTNULL - os demais exceto os Nulos

&#x09;

&#x09;

