# What is RyansCompiler ?

Ryans Compiler is designed to receive a SQL query and transform it into a structure that the data access layer can use not only to fetch the requested data but also to insert data and create and update structures.

## Symbol Table

The symbol table is an important part of the compiler because it is responsible for saving the tokens recognized by the lexical analyzer and sharing them among all the steps within a compiler. In RyansDB, it is implemented using a linear ordered list, **but this will probably change in the near future to a hashtable or binary search implementation.**

Look up the code [here](https://github.com/RyanMouraBrocco/RyansDB/tree/main/src/Compiler/SymbolTable).

## Lexical Analyzer

For our lexical analyzer i need to decide whats will be the tokens and reserved words. Then we will used the table below as a definition

First of all, we need to create our lexical analyzer (a.k.a. scanner) to tokenize the plain text received from the [[RyansProtocol|Ryans-Protocol]]. The lexical analyzer used here is entirely developed by myself and **must not** be used in a production environment. If you are looking for a professional lexical analyzer, I recommend you consider market solutions such as [flex](https://en.wikipedia.org/wiki/Flex_(lexical_analyser_generator)).

For our lexical analyzer, I need to decide what will be the tokens and reserved words. We will use the table below as a definition:

| Lexemes                    | Token                   |
| :------------------------- | :---------------------: |
| ([A-Za-z]+\|\[[A-Za-z]+\]) |  IDENTIFIER             |
| @[A-Za-z]+                 |  VARIABLE               |
| [0-9]+                     |  INTEGER_NUMBER         |
| [0-9]+.[0-9]*              |  DECIMAL_NUMBER         |
| ^'.*?'$                    |  STRING                 |
| SELECT                     |  SELECT                 |
| FROM                       |  FROM                   |
| WHERE                      |  WHERE                  |
| NULL                       |  NULL_VALUE             |
| NOT                        |  NOT                    |
| IS                         |  IS                     |
| INSERT                     |  INSERT                 |
| UPDATE                     |  UPDATE                 |
| DELETE                     |  DELETE                 |
| SET                        |  SET                    |
| INTO                       |  INTO                   |
| VALUES                     |  VALUES                 |
| DECLARE                    |  DECLARE                |
| INT                        |  INT                    |
| NVARCHAR                   |  NVARCHAR               |
| VARCHAR                    |  VARCHAR                |
| BIT                        |  BIT                    |
| NCHAR                      |  NCHAR                  |
| CHAR                       |  CHAR                   |
| PRIMARY                    |  PRIMARY                |
| FOREIGN                    |  FOREIGN                |
| KEY                        |  KEY                    |
| DATABASE                   |  DATABASE               |
| TABLE                      |  TABLE                  |
| CREATE                     |  CREATE                 |
| DROP                       |  DROP                   |
| ALTER                      |  ALTER                  |
| ADD                        |  ADD                    |
| CONSTRAINT                 |  CONSTRAIN              |
| UNIQUE                     |  UNIQUE                 |
| INDEX                      |  INDEX                  |
| AND                        |  AND                    |
| OR                         |  OR                     |
| *                          |  ASTERISK               |
| ,                          |  COMMA                  |
| .                          |  DOT                    |
| ;                          |  SEMICOLON              |
| >                          |  GREATER_THAN           |
| >=                         |  GREATER_OR_EQUAL_THAN  |
| <                          |  LESS_THAN              |
| <=                         |  LESS_OR_EQUAL_THAN     |
| =                          |  EQUAL                  |
| (                          |  LEFT_PARENTHESIS       |
| )                          |  RIGHT_PARENTHESIS      |

For the execution of the lexical analyzer, I created a state machine (non-deterministic automata) to simplify the understanding of the code. However, the implementation does not use a state machine. The code uses a "procedural" approach instead because it is simpler and more performant than creating a non-deterministic automata code or converting it to deterministic automata code. Look at the state machine as a guide for what the lexical analyzer should recognize.

<p align="center">
  <img src="https://github.com/RyanMouraBrocco/RyansDB/blob/main/docs/imgs/compiler/state_machine_lexycal_analyzer_p1.png" />
</p>
<p align="center">
  <img src="https://github.com/RyanMouraBrocco/RyansDB/blob/main/docs/imgs/compiler/state_machine_lexycal_analyzer_p2.png" />
</p>
<p align="center">
  <img src="https://github.com/RyanMouraBrocco/RyansDB/blob/main/docs/imgs/compiler/state_machine_lexycal_analyzer_p3.png" />
</p>
<p align="center">
  <img src="https://github.com/RyanMouraBrocco/RyansDB/blob/main/docs/imgs/compiler/state_machine_lexycal_analyzer_p4.png" />
</p>
<p align="center">
  <img src="https://github.com/RyanMouraBrocco/RyansDB/blob/main/docs/imgs/compiler/state_machine_lexycal_analyzer_p5.png" />
</p>
<p align="center">
  <img src="https://github.com/RyanMouraBrocco/RyansDB/blob/main/docs/imgs/compiler/state_machine_lexycal_analyzer_p6.png" />
</p>

The `EndChar` function is declared in the code to define which character is an end character.

Look up the code [here](https://github.com/RyanMouraBrocco/RyansDB/tree/main/src/Compiler/LexycalAnalyser)

## Syntax Analyzer

For our syntax analyzer, we need to determine how our grammar works and if the tokens parsed in the lexical analyzer are in a correct order. Again, this is just a study/teaching project, and everything here should not be used in a production environment. If you are looking for a syntax analyzer, I recommend using [Yacc](https://en.wikipedia.org/wiki/Yacc).

The grammar here must be a Context-Free Grammar, and for this, we will use the [BNF (Backus-Naur Form)](https://en.wikipedia.org/wiki/Backus%E2%80%93Naur_form) notation to define our grammar.

Context-Free Grammar


#### Logical Operation
```
<logical_expression> ::= <logical_expression> OR <logical_expression> | <and_expression>

<and_expression> ::= <and_expression> AND <and_expression> | <token_expression>

<token_expression> ::= NOT <null_expression> | ( <logical_expression> ) | <comparison_expression>

<comparison_expression> ::= <factor_expression> = <factor_expression> | <factor_expression> like <factor_expression> | <factor_expression> > <factor_expression> | <factor_expression> >= <factor_expression> | <factor_expression> < <factor_expression> | <factor_expression> <= <factor_expression> | <factor_expression>

<factor_expression> ::= IDENTIFIER.IDENTIFIER | IDENTIFIER | VARIABLE | STRING | INTEGER_NUMBER | DECIMAL_NUMBER | <null_expression>

<null_expression> ::= NULL_VALUE
```

#### SELECT
```
S -> select A from F ; | select A from F where C ;
A -> * | *,A | identifier,A | identifier
F -> F inner join O on C | O
O -> identifier identifier | identifier
C -> Conditional_Operation
```

#### INSERT
```
I -> insert into identifier values (A) ;| insert into identifier (A) values (A) ;
A -> identifier,A | identifier
```

#### UPDATE
```
U -> update N set S where C ;
S -> IF = F,S | IF = F
N -> identifier | identifier identifier
F -> IF | variable | string | integer_number | decimal_number | null_value
IF -> identifier.identifier | identifier
C -> Conditional_Operation
```

#### DELETE
```
U -> delete N where C ;
N -> identifier | identifier identifier
C -> Conditional_Operation
```

#### CREATE DATABASE
```
D -> create database identifier ;
```

#### DROP DATABSE
```
D -> drop database identifier ;
```

#### CREATE TABLE
```
T -> create table identifier (D) ;
D -> identifier TY , D | identifier TY TE, D | identifier TY TE | identifier TY
TY -> integer_number | decimal_number | nvarchar( integer_number ) | varchar ( integer_number ) | nchar( integer_number ) | char ( integer number ) 
TE -> TEC TE | TEC
TEC -> primary key | null | not null | unique
```

#### ALTER TABLE
```
T -> alter table identifider add column B;
B -> add column D| drop column identifier | add foreign key identifier references identifider (identifier)
D -> identifier TY TE | identifier TY
TY -> integer_number | decimal_number | nvarchar( integer_number ) | varchar ( integer_number ) | nchar( integer_number ) | char ( integer number )
TE -> TEC TE | TEC
TEC -> primary key | null | not null | unique
```

#### DROP TABLE
```
T -> drop table identifier ;
```
