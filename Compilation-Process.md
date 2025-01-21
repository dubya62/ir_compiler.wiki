# Command Line Argument parsing
* Parse command line arguments and set the state of the program
* Get the names of files to compile

# Lexer
* Break up a C source file into tokens

# Normalizer
* Remove comments
* Check the syntax of compiler directives
* Combine strings/characters into single tokens
* Remove whitespace characters
* Combine floats into single tokens

# Preprocessor
* Handle Compiler directives
* Currently working: 
    - include
    - ifdef, ifndef, define, undefine

# Simplifier
* Convert types to $TYPE
* Handle typedefs
* Generalize variables using scopes

# Converter
* Convert else ifs to else and if
* Convert breaks into jumps
* Convert while loops to if statements and jumps
* Convert for loops to if statements and jumps
