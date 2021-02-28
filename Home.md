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

* ## {} curly braces
  1. Use for sequence builder
     `[user@localhost ~]$ echo {a..z..2}`
     `a c e g i k m o q s u w y`
  2. Way of generating parameter expansion
      Parameter expansion involves what it says on the box: it takes the variable or expression within the braces and expands it to whatever it 
      represents.
     `$a="Too longgg"`
     `$echo ${a%gg}`
     _Breaking this down_
     * ${...} tells the shell to expand whatever is inside it
     * a is the variable you are working with
     * % tells the shell you want to chop something off the end of the expanded variable (“Too longgg”) and gg is what you want to chop off.


   
  


### [] square braces -- to in arithmetic operation, condition
  * Square brackets are used in globbing for sets of characters

* () parenthesis --> user to specify the variable
* * star --> multiple character replacement
* & AND --> and operator, background run the script
* % percentage --> used in arithmetic operation
* $ Dollar --> call variable
* Hash --> comment lines & count total items

* @ at sign --> separator single positional parameter

## Terms and Definitions
### Globbing
* Using wildcards to get all the results that fit a certain pattern is precisely what we call globbing.
* globbing is for matching against existing files and directories



