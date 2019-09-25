# Welcome to the 21sh wiki!

21sh is a project that makes you create a summary but functional shell. 

It is more complete than minishell since it contains the redirections, pipes and other general improvements.
## Features
### Keyboard shortcut
```
- SIGNALS:
Ctrl-D: Deletes backwards when the cursor is on a character in my user entry
		Exits the shell when the user entry is empty
Ctrl-C : empties the current buffer of the user entry and returns the prompt

- DISPLAY:
Ctrl-A : Moves the cursor to the beginning of the line
Ctrl-E : Moves the cursor to the end of the line
Ctrl-K : Cuts the line
Ctrl-L : Copies the line
Ctrl-P : Pastes the line
Ctrl-B : Moves the cursor one word to the left
Ctrl-C : Moves the cursor one word to the right
Ctrl-U : Moves the cursor one line up
Ctrl-F : Moves the cursor one line down
The arrows are used logically.
```
### Shell options

[--help] Print shell help and exit
[- l]    Load history file into the shell

### Builtins

 - echo [POSIX COMPLIANT]

```
[-n] Does not print '\n' after the last argument.

\a
Write an <alert>.
\b
Write a <backspace>.
\f
Write a <form-feed>.
\n
Write a <newline>.
\r
Write a <carriage-return>.
\t
Write a <tab>.
\v
Write a <vertical-tab>.
```
 - env [POSIX]
```
[--help] Print help and exit
[-i]     Allow to pass custom environnement variables
[-v]     Activates the verbose mode, which display more informations
[-0]     Does not print new line when printing environnement variables
```
 - setenv
```
usage: setenv VAR1=VALUE1 VAR2=VALUE2 ...
```
 - unsetenv
```
usage: unsetenv VAR1 VAR2 ...
```
- exit [POSIX COMPLIANT]
```
  When a valid numeric argument is specified, exit with passed value
  If multiple arguments are specified, an too many arguments error will be printed
  If a non-numeric value is specified as argument, return code will be set to 255 and an "invalid arguments" error will be printed
```
- cd [POSIX COMPLIANT]
```
usage: cd path...
```

## How to use the our 21sh
It's actually very sinple to use it:
```
1) open your terminal
2) git clone https://github.com/lubenard/21sh.git
3) cd 21sh
4) make
5) ./21sh
```
