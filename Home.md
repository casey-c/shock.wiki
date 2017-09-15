Welcome to the shock wiki!

Style Guide:
* Expand tab to 4 spaces
* 80 line width
* same line squiggles
* allow 2 line ifs with no braces needed
* function comments describing function
* newlines breaking unrelated code statements
* camelCase for named stuff
* all caps constants
* declare vars as close to where you use them
* header files chunk at the top explaining usage of class, rest of it should be relatively clean
* smart pointers instead of regular old c style ones
* use const and pass by reference as much as possible
* break up \#includes by category
* for, if, etc. -- put a space between special words and the first open parens
* no space touching inside of parens
* declare vars one one line if related (and obviously same type), otherwise break up declarations logically
* declare and initialize vars on same line if possible
* if setting all vars equal, put it on a new line
* okay to use abbreviations (e.g. num for number)
* prepend ptr to pointer var names
* prepend itr to iterator var names
* if a block ends with a curly }, leave a blank line between it and the next code, unless in an if-else scenario
* comments on if () condition can go on the same line as the parens
* if we have a classic pointer, attach the \* to the type
* multi-line comments should be relatively well written / punctuated, single lines can be lazier (lower case, no unnecessary punc.)
* public, protected, private ordering (omit those that aren't used)
* function ordering -> put it into categories, order it logically inside those categories
* use preincrement instead of post, except when needed
* don't sneak into increments (whether pre/postfix) into other lines; make it clear
* close files as soon as you're done with em
* sizeof() -- use the variable name not the type
* avoid mem leaks
* break up long argument chains onto a new line if passed the 80 char limit, line up the first argument of the next line with the first argument of the one above (make it look good)
* filenames all lowercase with the same name as the class they are used for
* switch statements are ok to use, especially when they can replace an if-elseif-... type block with 4 or more branches
* functions should have a single logical purpose (e.g. don't have readAndPrint() that handles both full on, separate that into individual read() and print() functions)
* try and keep functions to one screen at a maximum (break it up and modularize it to make it smaller)
* use TODO's, but make sure you get to em
* use meaningful git commits (basic message up top, followed by more detailed summary)
* stick to git flow best practices
* arguments: necessary stuff first (in some sort of logical order), optional stuff later