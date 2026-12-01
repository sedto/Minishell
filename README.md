# Minishell

*42 Lausanne project, written in C. A small Unix shell inspired by bash, built by a team of two. I mainly worked on the parsing.*

![A terminal feeding a chain of programs through pipes](docs/hero.jpg)

## In short

**The project.** Rebuild the core of a shell: read a line, understand it, and run the right programs with the right inputs and outputs.

**What we built.** An interactive shell with a prompt and history, pipes, redirections, heredocs, quotes, variables, signals and seven built-in commands.

**What we learned.**

| Topic | In practice |
|---|---|
| Parsing | splitting a line into tokens, checking the syntax, building commands |
| Processes | `fork`, `execve`, `waitpid` and exit statuses |
| File descriptors | `pipe`, `dup2`, and closing every end that isn't needed |
| Signals | making Ctrl-C and Ctrl-\ behave as in a real shell, with a single global variable |
| Teamwork | agreeing on the data structure that links parsing to execution |

---

## Features

| | Supported |
|---|---|
| Pipes | `cmd1 \| cmd2 \| cmd3` |
| Redirections | `<` `>` `>>` and heredoc `<<` |
| Quotes | `'single'` keeps everything as is, `"double"` still expands variables |
| Variables | `$NAME` and `$?` |
| Built-ins | `echo -n`, `cd`, `pwd`, `export`, `unset`, `env`, `exit` |
| Keys | Ctrl-C gives a new prompt, Ctrl-D leaves, Ctrl-\ does nothing at the prompt |
| Comfort | command history and line editing with readline |

---

## From a line to a result

![The six stages between the typed line and its execution](docs/pipeline.svg)

The parsing produces a linked list with one entry per command:

```c
typedef struct s_cmd
{
    char            **args;     // the command and its arguments
    t_file          *files;     // its redirections, in order
    struct s_cmd    *next;      // the command after the pipe
}   t_cmd;
```

This is the contract between the two halves of the project: the parser fills it, the executor reads it.

---

## Running commands

![One child process per command, connected by pipes](docs/processes.svg)

- A built-in used **alone** runs inside the shell itself. That is how `cd` and `export` can change the shell's own state.
- In a pipeline, every command runs in its own child process.
- A command without a `/` is searched in the folders listed in `PATH`.

---

## Try it

You need `readline`: `brew install readline` on macOS, `sudo apt install libreadline-dev` on Ubuntu.

```bash
make
./minishell
```

A real session:

```text
minishell$ echo "Hello from $USER"
Hello from student
minishell$ echo 'no expansion: $USER'
no expansion: $USER
minishell$ printf "banana\napple\ncherry\n" > fruits.txt
minishell$ cat < fruits.txt | sort | head -2
apple
banana
minishell$ export PROJECT=minishell
minishell$ env | grep PROJECT
PROJECT=minishell
minishell$ nosuchcommand
minishell: nosuchcommand: command not found
minishell$ echo $?
127
```

---

## Project layout

| Folder | Role |
|---|---|
| `src/` | main loop |
| `parsing/srcs/` | cleaning, lexer, expander, parser and heredoc |
| `execution/srcs/` | executor, built-ins, environment and signals |
| `includes/` | the shared header |
| `libft/` | our C library |

---

*More of my 42 projects: [Philosophers](https://github.com/sedto/Philo) · [Push Swap](https://github.com/sedto/PushSwap) · [So Long](https://github.com/sedto/So_Long) · [C++98 modules](https://github.com/sedto/CPP-98) · [NetPractice](https://github.com/sedto/NetPratice)*
