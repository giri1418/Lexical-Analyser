## Lexical Analyzer in C

## Overview

This project implements a basic lexical analyzer in C. It reads a .c source file, identifies lexemes, classifies tokens, and reports selected lexical errors with line numbers.

## Features
- Recognizes C keywords and identifiers.
- Classifies integer, floating-point, character, and string constants.
- Identifies operators and special symbols.
- Recognizes preprocessor directive lines.
- Skips single-line (//) and multi-line (/* ... */) comments.
- Reports selected lexical errors, including invalid characters, malformed numeric constants, unterminated strings/comments, and invalid character constants.
- Prints tokens in a table with their lexemes and token types.


## Project Files

- main.c — validates command-line arguments, checks the source file extension, opens the source file, and starts analysis.
- lexical.c — contains token recognition, classification, and lexical analysis logic.
- lexical.h — defines token types, the Token structure, and function declarations.
- input.c — sample C source file for testing.

## Requirements
- GCC compiler
- Linux terminal or another environment with a compatible C compiler

## Compilation
Run these commands from the project directory:
gcc -Wall -Wextra main.c lexical.c -o lexical
Run
Pass a C source file as a command-line argument:
./lexical input.c

The program prints a LEXEME and TOKEN TYPE table. It also prints diagnostic messages for detected lexical errors.

Example Input
The included input.c contains examples of:
- #include preprocessor directive
- Keywords such as int, float, char, if, and return
- Identifiers such as count, price, and grade
- Integer and floating-point constants
- Character and string literals
- Operators such as >=, &&, !=, and ++
- Special symbols such as parentheses, braces, commas, and semicolons

## Token Categories
Token type	Description
KEYWORD	Recognized C keyword
IDENTIFIER	User-defined name
INTEGER_CONSTANT	Integer numeric constant
FLOATING_CONSTANT	Floating-point numeric constant
CHARACTER_CONSTANT	Character constant
STRING_LITERAL	String literal
OPERATOR	Recognized operator
SPECIAL_SYMBOL	Delimiter or punctuation symbol
PREPROCESSOR_DIRECTIVE	Line beginning with #
INVALID	Lexeme classified as invalid


## Notes and Limitations
This is an educational lexical analyzer, not a complete implementation of the C language standard. It recognizes a selected set of operators and token patterns; some valid C constructs may not be handled fully. For example, the current operator logic does not cover every C operator such as ->, <<, >>, +=, or .... Use it as a learning project and extend the token rules as needed.

## Author
Kancharla Giri Babu

## Github : 
https://github.com/giri1418/Lexical-Analyser