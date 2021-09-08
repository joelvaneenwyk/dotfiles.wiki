# Troubleshooting

## Windows

### Powershell Launches New Window

Behavior: Every time you run any command in PowerShell, it pops up a new window. This means that even simple commands like 'dir' will not work. This can, perhaps, be caused by many things but the only case seen while working on `dotfiles` has been due to an incorrect/empty `PATHEXT`.

