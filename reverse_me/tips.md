# Tips

What I learned from what I found on Internet for Reverse Engineering a program

## GDB guide

There are a few things I can do to understand what a program does/calls.
- ```bash nm program``` -> if symbols are present, show external and internal functions
- ```bash strings program``` -> get str present in files, like hardcoded string in program
-  ```bash objdump -d program | less``` -> diassemble the program
