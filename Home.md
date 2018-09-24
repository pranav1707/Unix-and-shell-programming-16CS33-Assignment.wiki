# Welcome to the Unix-and-shell-programming-16CS33-Assignment wiki!

 ****## Description of nano command along with its options****

  #### This manual page briefly documents the nano command.

   ### ### nano is a small, free and friendly editor which aims to replace Pico, the default editor included in the non-free Pine 
### ###  package. Rather than just copying Pico's look and feel, nano also implements some missing (or disabled by default) features in Pico, such as "search and replace" and "go to line and column number.


 1) ### -O (--morespace)
###  Use the blank line below the titlebar as extra editing space.

 2) ### -P (--preserve)
###  Preserve the XON and XOFF sequences (^Q and ^S) so they will be caught by the terminal

 3) ### -Q str (--quotestr=str)
###  Set the quoting string for justifying. The default is "^([ \t]*[#:>\|}])+" if extended regular expression support is available, or "> " otherwise. Note that \t stands for a Tab.

 4)### ### -R (--restricted)
###  Restricted mode: don't read or write to any file not specified on the command line; read any nanorc files; allow suspending; allow a file to be appended to, prepended to, or saved under a different name if it already has one; or use backup files or spell checking. Also accessible by invoking nano with any name beginning with 'r' (e.g. "rnano").

 5)### ### -S (--smooth)
### ### ### Enable smooth scrolling. Text will scroll line-by-line, instead of the usual chunk-by-chunk behavior.