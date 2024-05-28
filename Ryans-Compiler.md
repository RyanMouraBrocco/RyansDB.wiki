# What is Ryans Compiler ?

Ryans Compiler is designed to receive a SQL query and transform it into a structure that the data access layer can use not only to fetch the requested data but also to insert data and create and update structures.

## Lexical Analyzer

For our lexical analyzer i need to decide whats will be the tokens and reserved words. Then we will used the table below as a definition

First of all, we need to create our lexical analyzer (a.k.a. scanner) to tokenize the plain text received from the [[RyansProtocol|Ryans-Protocol]]. The lexical analyzer used here is entirely developed by myself and **must not** be used in a production environment. If you are looking for a professional lexical analyzer, I recommend you consider market solutions such as [flex](https://en.wikipedia.org/wiki/Flex_(lexical_analyser_generator)).

For our lexical analyzer, I need to decide what will be the tokens and reserved words. We will use the table below as a definition:

| Lexemes           | Token                   |
| :---------------- | :---------------------: |
| [A-Za-z]+         |  IDENTIFIER             |
| [0-9]+            |  INTEGER_NUMBER         |
| [0-9]+.[0-9]*     |  DECIMAL_NUMBER         |
| ^'.*?'$           |  STRING                 |
| SELECT            |  SELECT                 |
| *                 |  ASTERISK               |
| ,                 |  COMMA                  |
| .                 |  DOT                    |
| ;                 |  SEMICOLON              |
| FROM              |  FROM                   |
| WHERE             |  WHERE                  |
| >                 |  GREATER_THAN           |
| >=                |  GREATER_OR_EQUAL_THAN  |
| <                 |  LESS_THAN              |
| <=                |  LESS_OR_EQUAL_THAN     |
| =                 |  EQUAL                  |
| NULL              |  NULL                   |
| NOT               |  NOT                    |
| IS                |  IS                     |
| [                 |  LEFT_BRACKET           |
| ]                 |  RIGHT_BRACKET          |
| (                 |  LEFT_PARENTHESIS       |
| )                 |  RIGHT_PARENTHESIS      |