# Basic Bash commands

### Navigation & file searching (TODO)

| Action | Bash/Zsh | PowerShell |
| --- | --- | --- |
| Print directory | `pwd` | `pwd` (`Get-Location`) |
| List Files | `ls` | `ls` / `dir` |
| List Hidden Files | `ls -a` | `ls -Force` |
| Change Dir | `cd <path>` | `cd <path>` (`Set-Location`) |
| Create File | `touch <file>` | `ni <file>` (`New-Item`) |
| Copy | `cp` | `cp` / `copy` (`Copy-Item`) |
| Move/Rename | `mv` | `mv` / `move` (`Move-Item`) |
| Delete | `rm` | `rm` / `del` (`Remove-Item`) |
| Force Delete | `rm -rf` | `rm -Recurse -Force` |
| Show the manual | `man <command>` | `help`, `man` (`Get-Help`) |
| History | `history` | `history` (`Get-History`) |

### Reading & Searching (TODO)

| Action | Bash/Zsh | PowerShell |
| --- | --- | --- |
| Read file content | `cat <file>` | `cat` / `type` (`Get-Content`) |
| See file content 
one page at a time | `less <file>` | `more` |
| First $n$ lines | `head -n 10` | `select -first 10` (`Select-Object -First 10`) |
| Last $n$ lines | `tail -n 10` | `select -last 10` (`Select-Object -Last 10`) |
| Live Log | `tail -f` | `Get-Content -Wait` |
| Search Text with Regex | [`grep](Basic%20Bash%20commands/grep%202b7aff999a6380028d28f5366c32241a.md) "txt"` | `sls "txt"` (`Select-String`) |
| Find File | `find . -name "X"` | `ls -r -filter "X"` (`Get-ChildItem -Recurse -Filter`) |
| Find File by Content | [`grep](Basic%20Bash%20commands/grep%202b7aff999a6380028d28f5366c32241a.md) -R "txt"` | `ls -r | sls "txt"` (`Get-ChildItem -Recurse | Select-String -Pattern "txt"`) |
|  |  |  |

[grep](Basic%20Bash%20commands/grep%202b7aff999a6380028d28f5366c32241a.md)

[find](Basic%20Bash%20commands/find%202b7aff999a638042a14cdae9c4d124c5.md)

[Regular Expression (e.g. regex)](Basic%20Bash%20commands/Regular%20Expression%20(e%20g%20regex)%202b7aff999a638075a8dcc8f3bc823764.md)