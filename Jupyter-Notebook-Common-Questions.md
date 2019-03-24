## Q1: I want to keep the notebook running even after closing connection with the server.
Solution 1: `screen` command.
- `screen`
  - start a new screen session.
- `screen -S <name>`
  - start a new screen session with a session name.
- `screen -ls`
  - list running sessions/screens
- `screen -r <name>`
  - attach to session name
- Ctrl-a + d
  - detach current screen session

[Screen User's Manual](https://www.gnu.org/software/screen/manual/screen.html)
[Screen Quick Reference](http://aperiodic.net/screen/quick_reference)

Solution 2:  `nohup` command.

## Q2: I want to trace the output after closing the page of a running notebook.
At present we cannot get the output if we reopen the notebook even if its kernel kept running.  So it's best to write the output to somewhere, e.g., a text file, rather than simply printing the results to the standard output.