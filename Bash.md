# Bash

If you are going to spend considerable time using Terminal, then it needs setting-up in a way that it does not fight you. Colors, shortcuts, smart tools, easy navigation, and ease of accessing files and folders between Terminal and your GUI are all essential in making Terminal your home.

As an end user of unix and unix-like systems, this is an earnest attempt to assist one who is new to such systems with two key objectives:

1. Enable a newbie to start with unix and unix-like systems with relative ease
2. Make command line interface (CLI) comfortable to use --- reinforcing item 1

### Conventions in this guide

1. Text in monotype font are commands, file names, scripts, instructions
2. Text in monotype enclosed by `<` and `>` are to placeholders for the user to input

## Unix philosophy

Unix programs generally follow the concept of _"Do one thing and do it well."_ This has resulted in numerous small, simple, modular, and robust programs that form a tool-chain of unix and unix-like systems. (Everything in unix and unix-like systems is either a file descriptor or a process.)

## What is Bash?

Bash is a command processor, which runs in a text window. User types a command here, typically in front of a prompt, usually a dollar sign ($), which causes actions. Bash behaviour is controlled by these files:

- `.bashrc` and `.bash_profile` -- startup script files containing startup instructions (these are automatically created upon first run of bash)
- `.aliases` -- create command shortcuts (this file needs to be created, see Aliases for details)

## Prompt ($)

Most default configurations have decent and useful prompt features, indicating, username, computer name and the folder (directory) the prompt is in, e.g.,

```bash
ckunte@air in ~/Projects 
```

Here `ckunte` is the username, `air` is the computer name, and `~` is the home folder, and `~/Projects` folder is the current location the prompt is at. In this case, typing `ls` lists files in `~/Projects`.

See howto set up [prettier prompt](#prettier-prompt) later in this article.

## Where are you?

While the location in the prompt shows relative to your home directory, sometimes you want to know where you are globally within the system. For this type `pwd` to get the full path of working directory. Different systems have different directory structure, see table below:

| System     | Home folder | Global location           |
| ---------- | ----------- | ------------------------- |
| BSD, macOS | `~`         | `/Users/ckunte`           |
| Cygwin     | `~`         | `C:\cygwin64\home\ckunte` |
| Linux      | `~`         | `/home/ckunte`            |

While BSD, macOS, and Linux are native unix and unix-like systems, Cygwin is not. Cygwin offers a unix-like familiar environment under Windows. The unix and unix-like programs are compiled to be executable in Windows, and hence its folder structure and global locations depend on where Cygwin was installed. (Typically Cygwin defaults to installing at `C:\cygwin64`)

### Changing directory

Opening a Terminal starts the session in typically the home `~` directory. To go to another directory, one needs to type `cd ~/Projects` to change directory to `~/Projects` directory for example.

If you find it cumbersome to use cd to change directory, then `autocd` (enables skipping the need to type `cd <dir>` and instead just type `<dir>` to go to that directory). To do this, add/enable the following in `~/.bashrc` file.

```bash
shopt -s autocd
```

### Links to locations (directories)

The command `ln` is your friend, which helps you create soft-links (shortcuts) via CLI. For example, if you oft-used folder (say, `favfolder` for example) is buried within folders (directories), you could create a shortcut to go to the folder in one `cd` command like this:

```bash
ln -s ~/folder/folder1/subfolder2/favfolder ~/favfolder 
```

This creates a shortcut file called `favfolder` in your `~` (Home) location. With this, now you can type `cd favfolder` and be in the `favfolder` instantly.

Key commands in this section:

- `ls` -- list contents of the directory
- `pwd` -- show path of working directory (global location)
- `cd <dir>` -- change directory to `<dir>`
- `ln <location> <shortcutname>` -- link (shortcut) creator

## Aliases

Aliases can be populated within `~/.bashrc` or in a separate file such as `~/.aliases` together with a pointer added into `~/.bashrc` with the following:

```bash
if [ -f "${HOME}/.aliases" ]; then
    source "${HOME}/.aliases"
fi
```

Examples of aliases:

```bash
alias open="cygstart"
alias subl="C:\"
```

## Prettier prompt

To make your prompt look pretty, add this to `~/.bash_profile` file:

```bash
git_branch() {
    git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/(\1)/'
}
PS1='\e[36m\u\e[39m at \e[35m\h\e[39m \e[93m\w\e[39m \e[32m$(git_branch)\e[39m\n$ '
```
