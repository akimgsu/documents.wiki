## File System Directory
* /bin — Essential User Binaries 
* /sbin — System Administration Binaries
* /usr — User Binaries & Read-Only Data & applications 
* /etc — Configuration Files (ASCII text)
* /var — Variable Data Files (log, cache, main ...)
* /tmp — Temporary Files
* /proc — Kernel & Process Files (memory)
* /sys - Virtual File System
* /lib — Essential Shared Libraries
* /root — Root Home Directory
* /home — Home Folders
* /boot — Static Boot Files
* /dev — Device Files
* /run — Application State Files

## Conmand Lind Tips
* history, Arrow Up & Down, ![#](history#), !!(last command)
* ctrl+a & ctrl+e: cursor forward & backward
 

## Accessing
* whoami ; groups ; id ; sudo -i; sudo -i passwd root; su -c 'echo $PATH'; su - -c 'echo $PATH' 
* su: Allow a user to become another user
* sudo: Allows a user to become another user, and execute commands as another user
* ssh: The ssh suite of commands allows secure remote logins, remote command execution, connection tunneling, and file
* ssh-keygen; ssh-copy-id <SECOND_PUBLIC_IP_ADDRESS>; ssh cloud_user@<SECOND_PUBLIC_IP_ADDRESS>; exit; eval $(ssh-agent -s); ssh-add;
* scp, sftp 

## Documentation
- man: uses vim keybindings
- info: use emacs keybindings and default GNU
- /usr/share/doc

## Manipulating Text Files
- I/O Redirection: Linux’s superpower, chain commands, send output to where you want, create text files
- grep: Utility that finds pattern matches, powerful when combined with regular expressions 
- File management: Standard file/directory management utilities, including: touch/ls/mv/cp/ rm/rename/mkdir/rmdir/


## Permissions & Links
- Hard/ Soft File Links
* * ln  [original filename] [link name] 
* * ln  -s [original filename] [link name] 
- Linux Permissions

| Octal       | Description |
| ----------- | ----------- |
| 0   | none                |    
| 1   | execute             |
| 2   | write               |
| 3   | write execute       |
| 4   | read                |
| 5   | read execute        |
| 6   | read write          |
| 7   | all                 |


| Class      | Description |
| ----------- | ----------- |
| u   | User       |
| g   | Group        |
| o   | Other       |
| a   | All        |


ex: chmod a+x script.sh; chmod -R go-wx my_dir; chmod u=rw, go=r file.txt

| Operator      | Description |
| ----------- | ----------- |
| +   | Add the specified modes |
| -   | Remove the specified modes        |
| =   | The specified modes are made the exact modes for the specified classes |


ex: chmod a+x script.sh; chmod -R go-wx my_dir; chmod u=rw, go=r file.txt

- Thu umask:  Default permissions for files is 666; directories are 777.

## Archive & compress File
* tar, star: Archiving is the process of collecting and storing one or more files/directories in a single file.
ex: tar cvfz test/test.tar.gz objects files
* gzip 

## File Structure

- /bin, /usr/bin, /usr/local/bin: basic linux command
- /sbin, /usr/sbin: system linux command
- /libXX, /usr/libXX/*.so
- /usr: applications & utilities
- /etc/passwd, /etc/hostname, /etc/httpd/conf.d/httpd.conf : system configulations - ASCII test
- /var : applications data ex) logs email...
- /tmp, /run :  temporary files
- /proc: snap shot for memory ex) ls /proc
- /sys: hardware information
- /root, /home/[user]: home directory
- /dev: devices file

## Commands
- man(manual)
ex) man ls /usr/share/man: space-> next page, enter-> next line, b-> backward, q-> quit
ex) man -k(list) passwd; man 5 passwd
- ls -a(all), -l(list), -R(sub-directory), -d(directory itself)
- mkdir -m(permission), -P(create parent directories), rmdir(-p), cd
ex) mkdir -m 777 test.dir
- cp -i(overwrite), -r(directory copy)
ex) cp /etc/passwd /etc/hosts conf.d/; cp conf.d conf.d.backup
- mv
- rm -r(directory) -f(force)

## Editors
- vi, vim, emacs, nano
- Command(esc), Input(a,i,o, A,I,O), Ex(:, /, ?) modes
-- :e! (cancel edit), :w, :w newfile(New name), :q!,  :wq, :r filename(insert the file)
-- /words (find), :%s/log/LOG/g (find & change all)
-- Environment : set number/nomumber, set ts=2(tab), set paste
-- vi ~/.vimrc(vi editor configration) 
- echo "content" > file.txt
- cat > file2.txt [input text] <control+d>(quit)

## Wildcard
- ?: matched any single charactor
- *: matched anything
- []: character class: ls [df]*(list start d or f ), ls file[a-c], ls *[12][5-7]
- extends {}: mkdir dir{1,2,3}, mkdir -p test/{dev,qa,prod}, mkdir dev{1..100}

## Multi command
- ;: date; who
- &&: condition command (if first one run then run second )
- ||: condition command (if first one failed then run second)

## Text: ASCII or Unicode
- file [filename], file /bin/ls
- cat(concatenate) -n(line number), cat file1 file2...,
- more: show 1 page,  more +/words file1,
- less, head, tail

## grep
- grep -rnw './' -e 'maxProfit'
- grep "class foo" **/*.c
• -r or -R is recursive,
• -n is line number, and
• -w stands for match the whole word.
• -l (lower-case L) can be added to just give the file name of matching files.
• -e is the pattern used during the search
histrory|grep app

