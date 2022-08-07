Pensando em alguns comandos do PostgreSQL:
1º - Deve-se manter a sintaxe correta sempre, independente da linguagem de programação.
2º - Deve-se atentar ao que cada comando faz, para saber como usar na hora certa.

DROP DATABASE: excluir um banco de dados
\l: visualizar as tabelas criadas
CREATE TABLE: para criar uma tabela

Sintaxe de insersão de horário no PostgreSQL
HH24:MI:SS
HORA:MINUTO:SEGUNDO
ex: 17:30:00

Para atualizar os registros de dados de uma tabela, podemos realizar um update.
Segue a sintaxe:

UPDATE [ ONLY ] table_name [ * ] [ [ AS ] alias ]
    SET { column_name = { expression | DEFAULT } |
          ( column_name [, ...] ) = [ ROW ] ( { expression | DEFAULT } [, ...] ) |
          ( column_name [, ...] ) = ( sub-SELECT )
        }


                [ WHERE condition | WHERE CURRENT OF cursor_name ]