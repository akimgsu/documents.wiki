## overview
- Shell is command interpreter.

### Kinds of shell
Bourne Shell(sh), C Shell(csh, tcsh), Korn Shell(ksh) Unix Shell, Bourne-again shell(bash) 

### Directory
- Cat /etc/shells, echo $SHELL 
- Change Shell:  chsh woo; /bin/sh; grep woo /etc/passwd

## SValuable
- lname=lee; echo $lname
- set | grep lname; unset lname

### Environment value
- export varName=value
- $PATH, $HOME, $USER, $SHELL

## Rules
- metacharacters echo *, echo a*, echo ???, touch myfile{1..3}, %, $, (), [] etc
- Quoting Rull : put metacharactes to normal character
- back slash(\) turn metacharacter to just character 
- single quote('') remove metacharacter echo "Today is $(date)" 
- double quote("") remove metacharacter except $, () : echo "Today is $(date)" 
- backtick: echo report-`date` , date +%Y%m%d

### Alias
- Alias: alias, unalias name, alias name='command' : alias c=clear 
- alias grep='grep --color=auto'
- alias l='ls -CF'
- alias la='ls -A'
- alias ll='ls -alF'
- alias rm='rm -i'
- prompt: -echo $PS1 : PS1=. \h(host)\u(user)\w(working directory)\W(working directory reletive) \d(date) \t(time) 
- PS1 and alias should be saved in .bashrc 