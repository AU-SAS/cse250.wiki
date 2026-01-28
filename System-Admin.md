# Customize Terminal Prompt

To customize your Ubuntu terminal prompt, you need to modify the PS1 environment variable in the ~/.bashrc file. This file is loaded every time a new terminal session starts.
1. Open the ~/.bashrc file
   Open the configuration file using a text editor like nano:
   bash
   nano ~/.bashrc

2. Modify the PS1 variable
   Locate the section that defines the PS1 variable. It usually looks similar to this, potentially with color codes:
   bash
   PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '

You can change the content within the single quotes. The prompt uses special backslash-escaped characters to display dynamic information:
\u: Username of the current user
\h: Hostname (short)
\w: Current working directory (full path)
\W: Basename of the current working directory (e.g., just Desktop instead of /home/user/Desktop)
\$: Displays # if the effective UID is 0 (root), otherwise $
\t: Current time in 24-hour HH:MM:SS format
\n: Newline
Example Customization:
To get a simple prompt showing [user@hostname dirname]$, change the line to:
bash
PS1='[\u@\h \W]\$ '

3. Apply the changes
   Save the file (Ctrl+O in nano, then Enter, then Ctrl+X to exit) and then apply the changes to your current terminal session by running the source command:
   bash
   `source ~/.bashrc`

The new prompt will also be used automatically in any new terminal windows you open.
Adding Color
You can add color using ANSI escape sequences. This is typically done by wrapping the relevant parts of the prompt with \[\033[...m\] for the color codes and \[\033[00m\] to reset the color.
Example of a green prompt:
bash
PS1='\[\033[01;32m\]\u@\h:\w\$\[\033[00m\] '
You can find more detailed documentation on prompt customization in the Bash Prompt HOWTO

4. Find the current working directory: `pwd`