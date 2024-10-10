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
| DECIMAL                    |  DECIMAL                |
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
| INNER                      |  INNER                  |
| JOIN                       |  JOIN                   |
| ON                         |  ON                     |
| COLUMN                     |  COLUMN                 |
| REFERENCES                 |  REFERENCES             |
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
<logical_expression> ::= <and_expression> OR <logical_expression> | <and_expression>

<and_expression> ::= <token_expression> AND <and_expression> | <token_expression>

<token_expression> ::= NOT <factor_expression> | ( <logical_expression> ) | <comparison_expression>

<comparison_expression> ::= <factor_expression> <compare_action> <factor_expression> | <factor_expression>

<compare_action> ::= > | >= | < | <= | =

<factor_expression> ::= <identifier_attribute> | VARIABLE | STRING | INTEGER_NUMBER | DECIMAL_NUMBER | NULL_VALUE

<identifier_attribute> ::= IDENTIFIER.IDENTIFIER | IDENTIFIER
```

#### SELECT
```
<select> ::= SELECT <select_item> FROM <from> ; | SELECT <select_item> FROM <from> WHERE <logical_expression> ;

<select_item> ::= * | *,<select_item> | IDENTIFIER,<select_item> | IDENTIFIER

<from> ::= <table_name> <join> | <table_name>

<join> ::= INNER JOIN <table_name> ON <logical_expression> | INNER JOIN <table_name> ON <logical_expression> <join>

<table_name> ::= IDENTIFIER IDENTIFIER | IDENTIFIER
```

#### INSERT
```
<insert> ::= INSERT INTO IDENTIFIER VALUES (<insert_values>) ; | INSERT INTO IDENTIFIER (<insert_identifiers>) VALUES (<insert_values>) ;

<insert_values> ::= <insert_value>,<insert_values> | <insert_value>

<insert_value> ::= VARIABLE | STRING | INTEGER_NUMBER | DECIMAL_NUMBER | NULL_VALUE

<insert_identifiers> ::= IDENTIFIER,<insert_identifiers> | IDENTIFIER
```

#### UPDATE
```
<update> ::= UPDATE IDENTIFIER SET <update_set> WHERE <logical_expression> ;

<update_set> ::= <identifier_attribute> = <factor_expression>,<update_set> | <identifier_attribute> = <factor_expression>
```

#### DELETE
```
<delete> ::= DELETE IDENTIFIER WHERE <logical_expression> ;
```

#### CREATE DATABASE
```
<create_database> ::= CREATE DATABASE IDENTIFIER ;
```

#### DROP DATABSE
```
<drop_database> ::= DROP DATABASE IDENTIFIER ;
```

#### CREATE TABLE
```
<create_table> ::= CREATE TABLE IDENTIFIDER ( <column_definition> ) ;

<columns_definitions> ::= IDENTIFIER <column_definition>,<columns_definitions> | IDENTIFIER <column_definition>

<column_definition> ::= <column_type> <column_constraints> | <column_constraints> <column_type> | <column_type>

<column_type> ::= INT | DECIMAL | <text_type>( INTEGER_NUMBER )

<text_type> ::= NVARCHAR | VARCHAR | NCHAR | CHAR

<column_constraints> ::= <column_constraint> <column_constraints> | <column_constraint>

<column_constraint> ::= PRIMARY KEY | NULL | NOT NULL | UNIQUE
```

#### ALTER TABLE
```
<alter_table> ::= ALTER TABLE IDENTIFIER <alter_command> ;

<alter_command> ::= ADD COLUMN <column_definition> | DROP COLUMN IDENTIFIER | ADD FOREIGN KEY IDENTIFIER REFERENCES IDENTIFIER (IDENTIFIER)
```

#### DROP TABLE
```
<drop_table> ::= DROP TABLE IDENTIFIER ;
```

## Semantic Analyzer

The semantic analyzer is an important process within a compiler that validates certain aspects that the syntax analyzer cannot. The first step of the semantic analyzer in the Ryans Compiler is to analyze only the `Logical Operation`, checking if the `comparision_expression` has matching types. Of course, in the future, this code will evolve to check for type mismatches, scope variations, and whether variables were previously declared.

The process of analyzing the semantics starts by looking for all the `logical_operation nodes` using a BFS search approach ([see more](https://en.wikipedia.org/wiki/Breadth-first_search)). After getting all the `logical_operation nodes` and saving them in a list, we need to check what a **logical_expression node** looks like.

<p align="center">
  <img src="https://github.com/RyanMouraBrocco/RyansDB/blob/main/docs/imgs/compiler/logical_expression_tree_example.png" />
</p>

The tree above is an example of how the abstract syntax tree could look for a `logical_operation node`. Based on the image, it is possible to notice that the green parts are the parts that we must check to ensure the data is valid. In the red parts, the code will only restart from the top (like recursion).

To analyze the green nodes, we must use the Depth-first search algorithm ([see more](https://en.wikipedia.org/wiki/Tree_traversal)), and we can find three scenarios:

1. We reach the `comparision_expression node`, then we need to check if the left and right nodes are of the same type or if it is an identifier **(the identifiers will be checked only at runtime)**.
2. We reach a `token_expression node` with two children, so we must check the second child node, which needs to be a `factor_expression`, and check if it is an `identifier`.
3. We reach a `token_expression node` with one child, so we must check the first child node, which needs to be a `factor_expression`, and check if it is an `identifier`.