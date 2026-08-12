# banco_dados

CRIAR TABELA 

CREATE TABLE nome da tabela;

ex: CREATE TABLE nome_da_tabela ( id INT PRIMARY KEY, nome VARCHAR(100), idade INT );


DROPAR TABELA 

Exclui a tabela inteira e todos os seus dados.
//DROP TABLE nome_da_tabela;


INSERIR

Adiciona novos dados em uma tabela.
INSERT INTO () VALUES ()

ex: INSERT INTO alunos (nome, idade) VALUES ('Pietra', 16);


SELECIONAR

Consulta os dados armazenados na tabela.
SELECT * FROM nome_da_tabela;


ALTERAR

Modifica dados que já existem na tabela.
UPDATE nome_da_tabela SET coluna = novo_valor WHERE condição;
 
ex: UPDATE alunos
SET idade = 17
WHERE nome = 'Pietra';



DELETAR

Remove registros da tabela.
DELETE FROM nome_da_tabela WHERE condição;

ex:DELETE FROM alunos WHERE nome = 'Pietra';
