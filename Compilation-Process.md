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

# Operator Converter
* Combine multi-token operations
* Break operations from returns and if statement headers
* Convert assignment operators to assignment and the operator
* Remove type casts using Type Checker
* Convert unary operators to binary operators
* Insert "call" and "access" tokens as operators
* Infer remaining types using Type Checker
* Break up lines so that no more than 1 operation happens per line (not including assignment)
* Remove unary plus and minus
* Convert arrow operator to deref and structure access
* Remove or-equal operators
* Normalize all if statements to require an else clause
* Remove logical or
* Remove logical and
* Remove logical not
* Remove parenthesis

# Type Checker
* Happens within the operator converter
* Generates a system independent type table for each identifier
* All types are now removed from the representation
