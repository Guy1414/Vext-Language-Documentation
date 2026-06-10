# Formal Language Grammar (EBNF)

This document provides the formal syntactic rules of the Vext programming language, modeled in Extended Backus-Naur Form (EBNF). It serves as the absolute source of truth for expression validity.

## Lexical Rules
Whitespace and comments are discarded by the lexer before grammatical parsing begins.
```text
<comment> ::= "//" <any_character_to_newline>
<identifier> ::= [a-zA-Z_] [a-zA-Z0-9_]*
<int_literal> ::= ("-" | "+")? [0-9]+
<float_literal> ::= ("-" | "+")? [0-9]+ "." [0-9]+
<string_literal> ::= '"' <any_character>* '"'
<bool_literal> ::= "true" | "false"
```

## Program Structure
A Vext program is a flat sequence of statements.
```text
<program> ::= <statement>*
```

## Statements
```text
<statement> ::= <variable_declaration> 
              | <function_declaration> 
              | <if_statement> 
              | <while_statement> 
              | <for_statement> 
              | <return_statement> 
              | <assignment_statement>
              | <expression_statement> 
              | <block_statement>

<block_statement> ::= "{" <statement>* "}"

<variable_declaration> ::= <type> <identifier> ("=" <expression>)? ";"
<type> ::= "int" | "float" | "bool" | "string" | "auto"

<function_declaration> ::= (<type> | "void") <identifier> "(" <parameters>? ")" <block_statement>
<parameters> ::= <parameter> ("," <parameter>)*
<parameter> ::= (<type> | "numeral") <identifier> ("=" <expression>)?

<if_statement> ::= "if" "(" <expression> ")" <block_statement> 
                   ("else" "if" "(" <expression> ")" <block_statement>)* 
                   ("else" <block_statement>)?

<while_statement> ::= "while" "(" <expression> ")" <block_statement>

<for_statement> ::= "for" "(" (<variable_declaration> | <expression_statement>) <expression> ";" <expression> ")" <block_statement>

<return_statement> ::= "return" <expression>? ";"
<assignment_statement> ::= <identifier> ( "=" | "+=" | "-=" | "*=" ) <expression> ";"
<expression_statement> ::= <expression> ";"
```

## Expressions & Operators
Expressions follow strict precedence climbing.
```text
<expression> ::= <assignment>

<assignment> ::= <logical_or> ( ( "=" | "+=" | "-=" | "*=" ) <assignment> )?

<logical_or> ::= <logical_and> ( "||" <logical_and> )*
<logical_and> ::= <equality> ( "&&" <equality> )*

<equality> ::= <relational> ( ( "==" | "!=" ) <relational> )*
<relational> ::= <additive> ( ( "<" | ">" | "<=" | ">=" ) <additive> )*

<additive> ::= <multiplicative> ( ( "+" | "-" ) <multiplicative> )*
<multiplicative> ::= <exponent> ( ( "*" | "/" | "%" ) <exponent> )*
<exponent> ::= <unary> ( "**" <exponent> )*

<unary> ::= ( "!" | "-" ) <unary> | <postfix>
<postfix> ::= <primary> ( "++" | "--" )?

<primary> ::= <int_literal> | <float_literal> | <bool_literal> | <string_literal> 
            | <identifier> 
            | <function_call> | <member_access> 
            | <cast>
            | "(" <expression> ")"

<cast> ::= "(" <type> ")" <primary>

<function_call> ::= <primary> "(" <arguments>? ")"
<arguments> ::= <expression> ("," <expression>)*

<member_access> ::= <primary> "." <identifier>
```
