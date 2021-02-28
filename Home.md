# Welcome to the Bash-Scripting wiki!

## A quick walkthrough of Special Character in Bash Scripting

* ### ^ carat/cap symbol 
  to grep text starting with OR it indicate the begging of line 
  In regular expressions, the carat symbol means **_"at beginning of line"_**; so, in order for a match to happen with your given example below, the 
  word "processor" must be found at the beginning of a line.
  `$grep -c ^processor /proc/cpuinfo`

* - arithmetic Operation
* = assign the value
* < less than
* > greater than
* / back slash --> arithmetic operation
* ? --> use to replace single character
  `[user@localhost ~]$ ls file?`
  `file1  file2  file3  file4`

* \ forward slash --> Escape Character, any character before forward slash consider as null character 

* | pipe --> to pass the output of one command to another

* ~ tilde Symbol --> home directory path

* revers quote --> To pass the command to the terminal
     $echo "To day Date is `date`"

* {} curly braces --> to specify the statement
* [] square braces -- to in arithmetic operation, condition 
* () parenthesis --> user to specify the variable
* * star --> multiple character replacement
* & AND --> and operator, background run the script
* % percentage --> used in arithmetic operation
* $ Dollar --> call variable
* Hash --> comment lines & count total items

* @ at sign --> separator single positional parameter





