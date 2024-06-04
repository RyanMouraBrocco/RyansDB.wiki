# What is RyansCompiler ?

Ryans Compiler is designed to receive a SQL query and transform it into a structure that the data access layer can use not only to fetch the requested data but also to insert data and create and update structures.

## Lexical Analyzer

For our lexical analyzer i need to decide whats will be the tokens and reserved words. Then we will used the table below as a definition

First of all, we need to create our lexical analyzer (a.k.a. scanner) to tokenize the plain text received from the [[RyansProtocol|Ryans-Protocol]]. The lexical analyzer used here is entirely developed by myself and **must not** be used in a production environment. If you are looking for a professional lexical analyzer, I recommend you consider market solutions such as [flex](https://en.wikipedia.org/wiki/Flex_(lexical_analyser_generator)).

For our lexical analyzer, I need to decide what will be the tokens and reserved words. We will use the table below as a definition:

| Lexemes                    | Token                   |
| :------------------------- | :---------------------: |
| ([A-Za-z]+\|\[[A-Za-z]+\])  |  IDENTIFIER             |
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

For the execution of the lexical analyzer, I created a state machine (non-deterministic automata) to simplify the understanding of the code. However, the implementation does not follow the state machine 100%. I reused some states to perform more than one character read. For example, the "Get Select" state will identify the string "SELECT" and create the token.


<p align="center">
  <img src="https://github.com/RyanMouraBrocco/RyansDB/blob/main/docs/imgs/compiler/state_machine_lexycal_analyzer_p1.png" />
</p>
<p align="center">
  <img src="https://github.com/RyanMouraBrocco/RyansDB/blob/main/docs/imgs/compiler/state_machine_lexycal_analyzer_p2.png" />
</p>