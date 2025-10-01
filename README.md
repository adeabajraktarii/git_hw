## Git Aliases Used in This Project

To make viewing the commit history easier and more visually appealing, a custom Git alias has been created. This alias formats the log to show:

- Short commit hash (yellow)  
- Relative commit date  
- Branch/tag info (red)  
- Commit message  
- Committer name (blue)  

### Alias Details

```ini
[alias]
    ld = log --pretty=format:"%C(yellow)%h %ad%C(red)%d %Creset%s%Cblue [%cn]" --decorate --date=relative
