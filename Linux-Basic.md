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

