## overview
Shell is command interpreter.

### Kinds of shell
Bourne Shell(sh), C Shell(csh, tcsh), Korn Shell(ksh) Unix Shell, Bourne-again shell(bash) 

### Directory
- Cat /etc/shells, echo $SHELL 
- Change Shell: chsh woo; /bin/sh; grep woo /etc/passwd

## Valuable
- lname=lee; echo $lname or ${lname}
- set | grep lname; unset lname

### Special valuable
- $0 : The name of the Bash script
- $1 - $9 : name of arguments
- $# : How many arguments were passed to the Bash script
- #@ : All The arguments
- $? : The exit status of the most recently run process
- $$ : The process ID of the current script

### Environment value
- export varName=value
- $PATH, $HOME, $USER, $SHELL

### Read
- read var1
- read -n3 var1
- read -p "input data:" var1

### If
- [[ -z String]] Empty string
- [[ -n String]] Not empty String
- [[! EXPR ]] Not
- [[ -e File ]] Exists
- [[ -r File ]] Readable
- [[ -w File ]] Writable
- [[ -h File ]] Symlink
### for: for do done

## Rules
- metacharacters echo *, echo a*, echo ???, touch myfile{1..3}, %, $, (), [] etc
- Quoting Rule : put metacharactes to normal character
- back slash(\) : turn metacharacter to just character 
- single quote('') remove metacharacter echo 'Today is $(date)' 
- double quote("") remove metacharacter except $, () : echo "Today is $(date)" 
- backtick: echo report-`date` , date +%Y%m%d

### Alias
- Alias: alias, unalias name, alias name='command' : alias c=clear 
- alias grep='grep --color=auto'
- alias l='ls -CF'
- alias la='ls -A'
- alias ll='ls -alF'
- alias rm='rm -i'
- prompt: echo $PS1 : PS1=. \h(host)\u(user)\w(working directory)\W(working directory relative) \d(date) \t(time) 
- PS1 and alias should be saved in .bashrc

## Redirection
- echo "This is a sample mail. bye" > message.txt
- STDIN:  0< , << : mailx -s "Sample Mail" akim92@gsu.edu 0< message.txt 
- STDOUT: 1> , >> : double means add exist one. : date 1> data.out; date >> date.out
- STDERR: 2> , >> : ls file10001 2> /dev/null(trash) 

## Pipeline
- ls –l | wc –l 
 
## Script & program
* collection of Linux command with permission ex) Chmod +x *.sh 

```
# :comment
#! /bin/bash :hash bang sub shell name
/bin/bash :subshell
df –h /:checking root disk. 
exit :done subshell
``` 
- understanding sub shell concept 
mkdir bin; cd bin; PATH=$PATH:~/bin

```
cat > varUsage.sh
#! /bin/bash
#: Author : woo
echo "[ /var Directory ]"
echo "=========="
echo =%Y-%m-%d
echo "=========="
du -sh /var 2> /dev/null
echo
```

chmod +x varUsage.sh
- PATH=$PATH:/home/... Adding other path   


## Positional Parameters
tsst.sh file1 file2... => $0   $1 $2 …. ${10} 
- number of arguments in $\# 
- list of all parameters in  \$\@ 

```
cat > parameter2.sh
#!/bin/bash
# Usage : parameter2.sh directory name
echo "[$1 Directory]"
date +%Y-%m-%d
du -sh $1 2> /dev/null
echo
exit: ctrl+d 
```

## Special shell variables 
ps -f
- login shell PID: $$ 
- working directory $PWD 
- parent process ID $PPID 

## Input & Output

### echo(output)
*echo [-n, -e] message

### read(input)
*read [-n, -t, -s] variable name
*ex) echo -n "Your name: " ; read name

### printf
*printf format
*ex) printf "Name: %s\tScore: %i\n" Kim 50 
*printf "|%-10x|%-10x|%10.2f\n" ubuntu kim 10

## Branching command
### exit
* echo $? (exit code for last command)

### test
* test 5 -lt 5; echo $? === [ 5 -lt 5 ]; echo $?
* test -d /tmp; echo $?
* let multi=5*5; echo $multi;

### if-then-else-fi
```
cat > if.sh
#!/bin/bash
if test -e /etc/passwd
then ls -l /etc/passwd
else
echo "/ect/passwd file does not exist"
fi
ctrl+d: finish
```

### case
```
cat > case.sh
#!/bin/bash
echo -n "What do you want?"
read answer
case $answer in
[Yy]es) echo "System restart";;
[Nn]o) echo "Shutdown the system";;
*) echo "entered incorrectly";;
esac
```
```
cat > case2.sh
cat << end
Please choose #
----------------------
1 : Check disk usage
2: Check the login user list
----------------------------
end
echo -n "number : "
read number
case $number in
1) df -h ;;
2) who;;
*) echo "Bad choice"
   exit 1 ;;
esac
exit 0
```

## Looping
### expr, let
* expr from /usr/bin/expr: type expr
```
x=1
x=$(expr $x + 1)
echo $x
```
* let from shell builtin: type let
```
x=1
let x++ or ((x=x+1))
echo $x
```

### while and until loop
* while do ~ done:
```
num=1
while test $num -le 5
do
echo num: $num
((num++))
done
``` 
* cf getend passwd [user]
 
* until do ~ done:
### for-loop
```
for num in $(seq 10)
do
echo $num
done
```

## Wildcard
- ?:  ls file? ex) file1, file2
- *:  ls file* ex) every file
- [..]: ls file[1-3] character class 
- {} mkdir dir{1,2,3}, mkdir dir{1-10}, mkdir -p test/{dev/qa,prod} 

## Multi Commands
- date; who
- date && who condition commands
- date || who 

## File 
- file /tmp/anaconda.log A
- file /bin/ls
- cat -n (line) filename filename2
- more filename : <space> next page <enter> next line <q> quit <b> back
- less -N filename
- head -n filename
- tail -n -f(follow) 
