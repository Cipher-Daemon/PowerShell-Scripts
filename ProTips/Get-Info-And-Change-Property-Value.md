> [!NOTE]
> This is an example (Need to write a better example)

```powershell
Get-ScheduledTask -ErrorAction Stop |Select-Object TaskPath, TaskName,state
```


```powershell
Get-ScheduledTask -ErrorAction Stop |
        Select-Object TaskPath, TaskName, @{
            Name = 'State'
            Expression = {
                switch ([int]$_.State) {
                    0       { 'Unknown' }
                    1       { 'Good' }
                    2       { 'Warning' }
                    default { 'Unknown' }
                }
            }
        }
```
