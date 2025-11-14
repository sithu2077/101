---
description: Basic Bash Scripting
created: 2025-11-14
---
# What is Bash

Bash is a command-line interpreter and scripting language for Unix-like operating systems like Linux and macOS. Bash stands for - 
- B - Bourne  
- A Again 
- SH - Shell.

When we type something like the following in the terminal:

```bash
which $SHELL
```

If the terminal uses bash, the following output will be appeared:

```bash
/bin/bash
```


## Bash Scripting

To write a bash script, the bash header known as **Shebang** must be included in the top of the bash file:

```bash
#!/bin/bash
```

- `#!` is called 'shebang'.
- `#!/bin/bash` is called 'shebang line'.

The bash script files are commonly end up with `.sh`.
 - For example - `install.sh`, `script.sh`, `myscript.sh` ...

The `bash` keyword is used for running bash scripts in terminal.
- For example - `bash myscript.sh`.
-  For a script to be directly executable by typing its name without typing `bash` (e.g., `./myscript.sh`), it must also have execute permissions set (e.g., `chmod +x myscript.sh`).

## Variables

Variables in bash are used to store data that can be used and manipulated throughout your script or command-line session. Bash variables are untyped, meaning they can hold any type of data.

```bash
name="Johnny"
```

- To access the value of a variable, prefix it with a dollar sign: `$name`

```bash
#!/bin/bash

hello="Hello, World!"
echo $hello
name="Johnny" 
echo "Hello, $name!" 
number=42 
echo "The number is $number"
```

## Environment Variables

Environment variables are special variables that affect the way processes run on your system. They are often used to store system-wide values like the location of executables or the default editor.

```bash
#!/bin/bash

# Display the PATH environment variable 
echo "Your PATH is $PATH"
```

## Local vs. Global Variables 

Local variables are only available within the block of code in which they are defined, such as within a function. Global variables are accessible from anywhere in the script.

Example: Local Variable
```bash
# Define a local variable in a function 
my_function() { 
    local local_var="I am local" 
    echo $local_var 
} 
my_function
```

## Other Variables

There are a few other variables that the system sets for you to use as well.

`$0` - The name of the Bash script.
`$1` - $9 - The first 9 arguments to the Bash script. (As mentioned above.) 
`$#` - How many arguments were passed to the Bash script. 
`$@` - All the arguments supplied to the Bash script. 
`$?` - The exit status of the most recently run process. 
`$$` - The process ID of the current script. 
`$USER` - The username of the user running the script. 
`$HOSTNAME` - The hostname of the machine the script is running on. `$SECONDS` - The number of seconds since the script was started. 
`$RANDOM` - Returns a different random number each time is it referred to.
`$LINENO` - Returns the current line number in the Bash script.

Example: using `$0`,`$1` and `$2` variables to create `greeter.sh`:

```bash
#!/bin/bash 
title_name=$0
first_name=$1
second_name=$2
echo "Hello, $first_name!"
echo "Hi, $second_name!"
echo "The script name is $title_name." 
```

And execute the script with the argument:

```bash
bash greeter.sh World Mom
```

The output would be:

```bash
Hello, World!
Hi, Mom!
The script name is greeter.sh
```

You can also use commands as variables:

```bash
#!/bin/bash
user=$(whoami)
date=$(date)
whereami=$(pwd)

echo "You are currently logged as $user and you are in directory $whereami. Also today is: $date"
```

## Read

The `read` command in Bash is a built-in command used to obtain ***input*** from the user or from a file. It pauses the script execution and waits for a user to type input, or it can read a line from a specified file descriptor.

```bash
read my_variable
echo "You entered: $my_variable"
```

The read command can be used within a while loop to process a file line by line:

```bash
#!/bin/bash

# Create a sample file
echo "Line 1" > sample.txt
echo "Line 2 with spaces" >> sample.txt
echo "Line 3" >> sample.txt

echo "Reading from sample.txt:"
while IFS= read -r line; do
    echo "Content: $line"
done < sample.txt
```

## Bash Arithmetic

### Let
- **let** is a built-in function of Bash that allows us to do simple arithmetic. 
- It follows as the following format:

```bash
#!/bin/bash

# Basic arithmetic using let

let a=5+4 
echo $a # 9 

let "a = 5 + 4" 
echo $a # 9 

let a++ echo $a # 10 
let "a = 4 * 5" 
echo $a # 20 

let "a = $1 + 30" 
echo $a # 30 + first command line argument
```

```bash
# Outputs
9 
9 
10
20 
45
```

Here is a table with some of the basic expressions you may perform:

| Operators  | Operation                                     |
| ---------- | --------------------------------------------- |
| +, -, *, / | addition, subtraction, multiply, divide       |
| var++      | Increase the variable var by 1                |
| var--      | Decrease the variable var by 1                |
| %          | Modulus (Return the remainder after division) |

### Expr
- **expr** is similar to let except instead of saving the result to a variable it instead prints the answer. 
- Unlike **let** you don't need to enclose the expression in quotes. 
- You also must have spaces between the items of the expression. 
- It is also common to use **expr** within command substitution to save the output to a variable.
- The syntax is as follows:

```bash
#!/bin/bash

# Basic arithmetic using expr

expr 5 + 4 

expr "5 + 4" 

expr 5+4 

expr 5 * $1 

expr 11 % 2 

a=$( expr 10 - 3 ) 
echo $a # 7
```

```bash
#Output
9 
5 + 4 
5+4 
60 
1 
7
```

### Double Parentheses
- We could save the output of a command easily to a variable. 
- This mechanism is also able to do basic arithmetic for us if we tweak the syntax a little.
- Here's an example to illustrate:

```bash
#!/bin/bash
# Basic arithmetic using double parentheses

a=$(( 4 + 5 ))
echo $a # 9

a=$((3+5))
echo $a # 8

b=$(( a + 3 ))
echo $b # 11

b=$(( $a + 4 ))
echo $b # 12

(( b++ ))
echo $b # 13

(( b += 3 ))
echo $b # 16

a=$(( 4 * 5 ))
echo $a # 20
```

```bash
#Outputs
9
8
11
12
13
16
20
```

### Length of a Variable
- If you want to find out the lengh of a variable (how many characters) you can do the following:

```bash
#!/bin/bash
# Show the length of a variable.

a='Hello World'
echo ${#a} # 11

b=4953
echo ${#b} # 4
```

```bash
#Outputs
11 
4
```

## Basic **if** Statement

- A basic if statement effectively says, **if** a particular test is true, then perform a given set of actions. If it is not true then don't perform those actions.

```bash
#!/bin/bash
# Basic if statement
echo "Enter a large number:"
read $number

if [[ $number -gt 100 ]] 
then 
	echo Hey that\'s a large number. 
	pwd 
fi
```

- Anything between **then** and **fi** (if backwards) will be executed only if the test (between the square brackets) is true.
- Using double brackets `[[ ... ]]` is a more advanced and generally preferred form of conditional expression compared to single brackets `[ ... ]`. While single brackets are POSIX compliant and work in most shells, double brackets offer several advantages.
- The square brackets `[ ... ]` are actually a reference to the command **test**, meaning that all of the operators that test allows may be used here as well.

| Operator              | Description                                                           |
| --------------------- | --------------------------------------------------------------------- |
| ! EXPRESSION          | The EXPRESSION is false.                                              |
| -n STRING             | The length of STRING is greater than zero.                            |
| -z STRING             | The lengh of STRING is zero (ie it is empty).                         |
| STRING1 = STRING2     | STRING1 is equal to STRING2                                           |
| STRING1 != STRING2    | STRING1 is not equal to STRING2                                       |
| INTEGER1 -eq INTEGER2 | INTEGER1 is numerically equal to INTEGER2                             |
| INTEGER1 -gt INTEGER2 | INTEGER1 is numerically greater than INTEGER2                         |
| INTEGER1 -lt INTEGER2 | INTEGER1 is numerically less than INTEGER2                            |
| INTEGER1 -ge INTEGER2 | INTEGER1 is numerically greater than or equal to INTEGER2             |
| INTEGER1 -le INTEGER2 | INTEGER1 is numerically less than or equal to INTEGER2                |
| -d FILE               | FILE exists and is a directory.                                       |
| -e FILE               | FILE exists.                                                          |
| -r FILE               | FILE exists and the read permission is granted.                       |
| -s FILE               | FILE exists and it's size is greater than zero (ie. it is not empty). |
| -w FILE               | FILE exists and the write permission is granted.                      |
| -x FILE               | FILE exists and the execute permission is granted.                    |
|                       |                                                                       |
|                       |                                                                       |

A few points to note:
- = is slightly different to -eq. `[[ 001 = 1 ]]` will return false as = does a string comparison (i.e. character for character the same) whereas `-eq` does a numerical comparison meaning `[[ 001 -eq 1 ]]` will return true.
- When we refer to **FILE** above we are actually meaning a path. Remember that a path may be absolute or relative and may refer to a file or a directory. 
- Because `[[ ... ]]` is just a reference to the command test we may experiment and trouble shoot with test on the command line to make sure our understanding of its behavior is correct.

## Nested **if** Statement

- You may have as many if statements as necessary inside your script.
- It is also possible to have an if statement inside of another if statement.

```bash
#!/bin/bash

# Nested if statements

echo "Enter a large number:"

read $number

if [ $number -gt 100 ] 
then 
	echo Hey that\'s a large number. 
	
	if (( $number % 2 == 0 )) 
	then 
		echo And is also an even number. 
	fi 
fi
```

## **if else** Statements

- Sometimes we want to perform a certain set of actions if a statement is true, and another set of actions if it is false. We can accommodate this with the **else** mechanism.

```bash
#!/bin/bash
# else example

if [ $# -eq 1 ] 
then 
	nl $1 
else 
	nl /dev/stdin 
fi
```

## **if elif else** Statements

- Sometimes we may have a series of conditions that may lead to different paths.

```bash
#!/bin/bash

# elif statements

if [ $1 -ge 18 ] 
then 
	echo You may go to the party. 
elif [ $2 == 'yes' ] 
then 
	echo You may go to the party but be back before midnight. 
else 
	echo You may not go to the party. 
fi
```

- You can have as many **elif** branches as you like. The final else is also optional.

## Boolean Operations

- Sometimes we only want to do something if multiple conditions are met. Other times we would like to perform the action if one of several condition is met. We can accommodate these with **boolean operators**.
	- **and** - &&
	- **or** - ||

```bash
#!/bin/bash

# and example

if [ -r $1 ] && [ -s $1 ] # if the file is readable and has a size greater than zero.
then 
	echo This file is useful. 
fi
```

```bash
#!/bin/bash

# or example

if [ $USER == 'bob' ] || [ $USER == 'andy' ] # if the user is either bob or andy
then 
	ls -alh 
else 
	ls 
fi
```

## **case** Statements

- Sometimes we may wish to take different paths based upon a variable matching a series of patterns. We could use a series of **if** and **elif** statements but that would soon grow to be unwieldy. Fortunately there is a **case** statement which can make things cleaner.

```bash
#!/bin/bash

# case example

case $1 in 
	start) 
		echo starting 
		;; 
	stop) 
		echo stoping 
		;; 
	restart) 
		echo restarting 
		;; 
	*) 
		echo don\'t know 
		;; 
esac
```

```bash
#!/bin/bash

# Print a message about disk useage.

space_free=$( df -h | awk '{ print $5 }' | sort -n | tail -n 1 | sed 's/%//' ) 
case $space_free in 
	[1-5]_) 
		echo Plenty of disk space available 
		;; 
	[6-7]_) 
		echo There could be a problem in the near future 
		;; 
	8*) 
		echo Maybe we should look at clearing out old files 
		;; 
	9*) 
		echo We could have a serious problem on our hands soon 
		;; 
	*) 
		echo Something is not quite right here 
		;; 
esac
```

## **while** Loops

- Bash loops are very useful. Loops allow us to take a series of commands and keep re-running them until a particular situation is reached. They are useful for automating repetitive tasks.
- One of the easiest loops to work with is **while** loops. They say, while an expression is true, keep executing these lines of code.

```mermaid
flowchart TB
a{while}
t[True]
f[False]
b[commands]
c[Done]
a-->t-->b
a-->f-->c
b-->a
```

```bash
#!/bin/bash

# Basic while loop

counter=1 
while [ $counter -le 10 ] 
do 
	echo $counter 
	((counter++)) 
done 

echo All done
```

```bash
# Output
1
2
3
4
5
6
7
8
9
10
All done
```

## **until** Loops

- The **until** loop is fairly similar to the **while** loop. The difference is that it will execute the commands within it until the test becomes true.

```bash
#!/bin/bash

# Basic until loop

counter=1 
until [ $counter -gt 10 ] 
do echo $counter 
((counter++)) 
done 

echo All done
```

- So by having both **while** and **until** we can pick whichever one makes the most sense to us and as a result, end up with code that is easier for us to understand when we read it.

## **for** Loops

- The **for** loop is a little bit different to the previous two loops. What it does is say for each of the items in a given list, perform the given set of commands.
- The for loop will take each item in the list (in order, one after the other), assign that item as the value of the variable **var**, execute the commands between do and done then go back to the top, grab the next item in the list and repeat over.

```bash
#!/bin/bash

# Basic for loop

names='Stan Kyle Cartman' 
for name in $names 
do 
	echo $name 
done 

echo All done
```

### Range
- We can also process a series of numbers.

```bash
#!/bin/bash

# Basic range in for loop

for value in {1..5} 
do 
	echo $value 
done 

echo All done
```

```bash
1 
2 
3 
4 
5 
All done
```

- It is also possible to specify a value to increase or decrease by each time. You do this by adding another two dots ( .. ) and the value to step by.

```bash
#!/bin/bash

# Basic range with steps for loop

for value in {10..0..2} 
do 
	echo $value 
done 

echo All done
```

```bash
10
8
6
4
2
0
All done
```

- On some versions of Bash the above may not work. If that is the case for you then you can also try the following alternative syntax:

```bash
#!/bin/bash

# Basic range with alternate syntax

for ((num = 1; num <= 5; num++)) 
do 
	echo $num 
done 

echo All done
```

```bash
1 
2 
3 
4 
5 
All done
```

- One of the more useful applications of for loops is in the processing of a set of files.

```bash
#!/bin/bash

# Make a php copy of any html files

for value in $1/*.html 
do 
	cp $value $1/$( basename -s .html $value ).php 
done
```

## Controlling Loops: **break** and **continue**

### break
- The break statement tells Bash to leave the loop straight away. It may be that there is a normal situation that should cause the loop to end but there are also exceptional situations in which it should end as well

```bash
#!/bin/bash

# Make a backup set of files

for value in $1/* 
do 
	used=$( df $1 | tail -1 | awk '{ print $5 }' | sed 's/%//' ) 
	if [ $used -gt 90 ] 
	then 
		echo Low disk space 1>&2 
		break 
	fi 
	cp $value $1/backup/ 
done
```

### continue
- The continue statement tells Bash to stop running through this iteration of the loop and begin the next iteration. Sometimes there are circumstances that stop us from going any further.

```bash
#!/bin/bash
# Make a backup set of files

for value in $1/*
do
	if [ ! -r $value ]
	then
		echo $value not readable 1>&2
		continue
	fi
	cp $value $1/backup/
done
```

## **select**

- The **select** mechanism allows you to create a simple menu system.

```bash
#!/bin/bash

# A simple menu system

names='Kyle Cartman Stan Quit' 

PS3='Select character: ' 

select name in $names 
do 
	if [ $name == 'Quit' ] 
	then 
		break 
	fi 
	echo Hello $name 
done 

echo Bye
```

- When invoked it will take all the items in **list** (similar to other loops this is a space separated set of items) and present them on the screen with a number before each item. A prompt will be printed after this allowing the user to select a number. When they select a number and hit _enter_ the corresponding item will be assigned to the variable **var** and the commands between do and done are run. Once finished a prompt will be displayed again so the user may select another option.

- A few points to note:
	- No error checking is done. If the user enters something other than a number or a number not corresponding to an item then **var** becomes null (empty)
	- If the user hits _enter_ without entering any data then the list of options will be displayed again.
	- The loop will end when an EOF signal is entered or the break statement is issued.
	- You may change the system variable **PS3** to change the prompt that is displayed.

## Functions

- Functions in Bash Scripting are a great way to reuse code.
- Think of a function as a small script within a script. 
- It's a small chunk of code which you may call multiple times within your script. 
- They are particularly useful if you have certain tasks which need to be performed several times.
- Instead of writing out the same code over and over you may write it once in a function then call that function every time.
- Creating a function is fairly easy. They may be written in two different formats:

```bash
function_name () {  
<commands>  
}

# or

function function_name {  
<commands>  
}
```

- A few points to note:
	- Either of the above methods of specifying a function is valid. Both operate the same and there is no advantage or disadvantage to one over the other. It's really just personal preference.
	- In other programming languages it is common to have arguments passed to the function listed inside the brackets (). In Bash they are there only for decoration and you never put anything inside them.
	- The function definition ( the actual function itself) must appear in the script before any calls to the function.

```bash
#!/bin/bash

# Basic function

print_something () { 
	echo Hello I am a function 
} 

print_something 
print_something
```

```bash
# Output
Hello I am a function 
Hello I am a function
```

- Best practice -->  `You should pick function names that are descriptive. That way it is obvious what task the function serves`.

### Passing Arguments
- It is often the case that we would like the function to process some data for us.

```bash
#!/bin/bash

# Passing arguments to a function

print_something () { 
	echo Hello $1 
} 

print_something Mars 
print_something Jupiter
```

```bash
#Output
Hello Mars 
Hello Jupiter
```

### Return Values
- Most other programming languages have the concept of a return value for functions, a means for the function to send data back to the original calling location. 
- Bash functions don't allow us to do this. They do however allow us to set a return status. 
- Similar to how a program or command exits with an exit status which indicates whether it succeeded or not. 
- We use the keyword **return** to indicate a return status.

```bash
#!/bin/bash

# Setting a return status for a function

print_something () { 
	echo Hello $1 
	return 5 
} 
print_something Mars 
print_something Jupiter 
echo The previous function has a return value of $?
```

```bash
# Output
Hello Mars
Hello Jupiter
The previous function has a return value of 5
```

- Tip --> `Typically a return status of 0 indicates that everything went successfully. A non zero value indicates an error occurred.`

```bash
#!/bin/bash
# Setting a return value to a function
# With Command Substitution

lines_in_file () { 
	cat $1 | wc -l 
} 
num_lines=$( lines_in_file $1 ) 

echo The file $1 has $num_lines lines in it.
```

## Variable Scope

- Scope refers to which parts of a script can see which variables. 
- By default a variable is **global**. This means that it is visible everywhere in the script. 
- We may also create a variable as a **local** variable. 
- When we create a local variable within a function, it is only visible within that function. To do that we use the keyword **local** in front of the variable the first time we set it's value.
- It is generally considered good practice to use **local** variables within functions so as to keep everything within the function contained. This way variables are safer from being inadvertently modified by another part of the script which happens to have a variable with the same name (or vice versa).
- Scope can sometimes be hard to get your head around at first. 
- If it seems a bit confusing, the best approach is to create a Bash script similar to the one above and tweak it several times setting and changing variables in different places then observing the behavior when you run it.

```bash
#!/bin/bash
# Experimenting with variable scope

var_change () {
	local var1='local 1'
	echo Inside function: var1 is $var1 : var2 is $var2
	var1='changed again'
	var2='2 changed again'
}

var1='global 1'
var2='global 2'

echo Before function call: var1 is $var1 : var2 is $var2

var_change

echo After function call: var1 is $var1 : var2 is $var2
```

```bash
# Output
Before function call: var1 is global 1 : var2 is global 2
Inside function: var1 is local 1 : var2 is global 2
After function call: var1 is global 1 : var2 is 2 changed again
```

- Best Practice --> `Always use local variables within functions. Use global variables as a last resort and consider if there is a better way to do it before using them.

## Overriding Commands
- It is possible to name a function as the same name as a command you would normally use on the command line. 
- This allows us to create a wrapper. eg. Maybe every time we call the command `ls` in our script, what we actually want is `ls -lh`.

```bash
#!/bin/bash
# Create a wrapper around the command ls

ls () { 
	command ls -lh 
} 

ls
```

- Tip --> `It's easy to forget the command keyword and end up in an endless loop. If you encounter this then you can cancel the script from running by pressing the keys CTRL c at the same time on your keyboard. CTRL c is a good way to cancel your script (or a program) whenever you get into trouble on the command line.`

## Design

- Creating functions in your Bash scripts is easy. Creating good functions that make your scripts easier to write and maintain takes time and experience however. As with most things with computers when you get to this level of complexity, there will be several ways you could achieve the desired outcome. Some will be better than others so take the time to think about different ways you could write your code and which way may be better.

- Sometimes better is least lines of code, sometimes better is easiest to modify later if requirements change. Sometimes better is the approach which is least prone to errors.

- If a particular task needs to be performed several times then it is a good candidate for placing within a function.

- Sometimes it is good to put ancillary tasks within functions too so that they are logically separate from the main part of the script. A common example is validating input (eg. making sure a specified file exists and is readable).

- A function is most reusable when it performs a single task and a single task only. Instead of having a large function, consider breaking it up into several functions and breaking the task up.

- You need to find the right balance however. If the functions are too large and take on too much processing then you don't get the full benefit. If you divide up into too many functions then your code can easily grow and become silly. With experience you will find that sweet spot in the middle.

## **tput**

- **tput** is a command which allows you to control the cursor on the terminal and the format of content that is printed. It is quite a powerful and complex tool.
- With **tput** and a bit of creativity you can create some really interesting effects. Especially so if you delay actions using the command **sleep**. Only use it when appropriate however. Most of the time just printing the processed data (without formatting) is more convenient for the user.

```bash
#!/bin/bash
# Print message in center of terminal

cols=$( tput cols )
rows=$( tput lines )

message=$@

input_length=${#message}

half_input_length=$(( $input_length / 2 ))

middle_row=$(( $rows / 2 ))
middle_col=$(( ($cols / 2) - $half_input_length ))

tput clear

tput cup $middle_row $middle_col
tput bold
echo $@
tput sgr0
tput cup $( tput lines ) 0
```

Note --> `Normally the first prompt (where we run the script) would be removed with the clear command. We have left it here only so you can see that it was run to get the script started.`

## Supplying Data

- Remember there are 3 ways in which you may supply data to a Bash script:
	- As command line arguments
	- Redirected in as STDIN
	- Read interactively during script execution

- Your script may use one or a combination of these but should always aim to be the most convenient for the user.
- Command line arguments are good as they will be retained in the users history making it easy for them to rerun commands. Command line arguments are also convenient when the script is not run directly by the user (eg, as part of another script or a cron task etc).
- Redirected from STDIN is good when your script is behaving like a filter and just modifying or reformatting data that is fed to it.
- Reading interactively is good when you don't know what data may be required until the script is already running. e.g. You may need to clarify some suspicious or erroneous input. Passwords are also ideally asked for this way so they aren't kept as plain text in the users history.

## Input Flexibility

- Think about how strict you are going to be with supplied data as well. The more flexible you can be the happier the end user is going to be. Think of someone supplying a date as an argument. They could supply the date as:

	**14-11-2025**

	or

	**14/11/2025**

	or

	**14:11:2025**

- We could write our script to insist on input in only one particular format. This would be easiest for us but potentially not convenient for the end user. What if they want to feed the date in as provided from another command or source that provides it in a different format?
- We should always aim to be most convenient for the end user as opposed to ourselves. After all, we'll write it once but they will run it many times.
- The command `sed` can easily allow us to accommodate many formats for input data.

```bash
#!/bin/bash
# A date is the first command line argument

clean_date=$( echo $1 | sed 's/[ /:\^#]/-/g' )

echo $clean_date
```

## Presenting Data

- Remember that the terminal and the nature of the commands you use there are typically a little different to your normal interaction with computers in a graphical user interface. 
- Again we want what is most convenient for the user. Often this is just to print the output as a plain result, without any formatting or fancy messages surrounding it. 
- Then it is easiest for the user to redirect the output into other commands for further processing or to a file for saving.

## Organizing Your Code

Presentation of your code is very important and you should take pride in it. Good structure makes it easier for you to see what the code is doing and harder to make silly mistakes (which can easily waste a lot of time or potentially worse if you don't realize the mistake).

It's common to take the approach of _'yeah yeah, that's other people though, I don't make those silly mistakes so I can be lazy and write sloppy code and it'll be fine.'_ Everyone can make mistakes, even [NASA](http://en.wikipedia.org/wiki/Mars_Climate_Orbiter#Cause_of_failure). Take the time to structure your code well and later on you'll be thankful you did.

- Indent your code and space it out well so that different sections are easily distinguished.
- Name variables and functions with descriptive names so it is clear what they represent and do.
- Use comments where appropriate to explain a bit of code who's operation is not immediately obvious.

## Summary

`read varName` --> Read input from the user and store it in the variable varName.

`/dev/stdin` --> A file you can read to get the STDIN for the Bash script

`let expression` --> Make a variable equal to an expression. 

`expr expression` --> print out the result of the expression. 

`$(( expression ))` --> Return the result of the expression. 

`${#var}` --> Return the length of the variable var.

`if` --> Perform a set of commands if a test is true.

`else` --> If the test is not true then perform a different set of commands.

`elif` --> If the previous test returned false then try this one.

`&&` --> Perform the and operation.

`||` --> Perform the or operation.

`case` --> Choose a set of commands to execute depending on a string matching a particular pattern.

`while do done` --> Perform a set of commands while a test is true.

`until do done` --> Perform a set of commands until a test is true.

`for do done` --> Perform a set of commands for each item in a list.

`break` --> Exit the currently running loop.

`continue` --> Stop this iteration of the loop and begin the next iteration.

`select do done` --> Display a simple menu system for selecting items from a list.

`function <name> or <name> ()` --> Create a function called **name**.

`return <value>` --> Exit the function with a return status of value.

`local <name>=<value>` --> Create a local variable within a function.

`command `<command> --> Run the command with that name as opposed to the function with the same name.

## Important Concepts

**Usability** --> Your choice of input methods will have an impact on how useable your script is

**Arithmetic** --> There are several ways in which to do arithmetic in Bash scripts. Double parentheses is the preferred method.

**Formatting** --> When doing arithmetic, the presence or absence of spaces (and quotes) is often important.

**Indenting** --> Indenting makes your code much easier to read. It get's increasingly important as your Bash scripts get longer.

**Planning** --> Now that your scripts are getting a little more complex you will probably want to spend a little bit of time thinking about how you structure them before diving in.

**Clarity** --> There are several Bash loop mechanisms. Pick the one which makes your code the easiest to follow.

**Planning** --> Now that your scripts are getting a little more complex you will probably want to spend a little bit of time thinking about how you structure them before diving in.

**Re-use** --> Functions allow us to easily re-use code making the code easier to manage and read.

**Planning** --> Now that your scripts are getting a little more complex you will probably want to spend a little bit of time thinking about how you structure them before diving in.

## References

- [Networkchunk's Bash Scripting](https://www.youtube.com/playlist?list=PLIhvC56v63IKioClkSNDjW7iz-6TFvLwS)
- [Ryans Tutorials' Bash Scripting](https://ryanstutorials.net/bash-scripting-tutorial/)