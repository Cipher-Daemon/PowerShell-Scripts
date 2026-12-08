# Built in Agents

example:
```powershell
[Microsoft.PowerShell.Commands.PSUserAgent]::Chrome
```

User agent spits out:
```
Mozilla/5.0 (Windows NT; Windows NT 10.0; en-US) AppleWebKit/534.6 (KHTML, like Gecko) Chrome/7.0.500.0 Safari/534.6
```


List of usable agents [\(source\)](https://learn.microsoft.com/en-us/dotnet/api/microsoft.powershell.commands.psuseragent?view=powershellsdk-7.6.0):

| Name             | Description                                  |
| ---------------- | -------------------------------------------- |
| Chrome           | Useragent string for Chrome (7.0).           |
| FireFox          | Useragent string for Firefox (4.0).          |
| InternetExplorer | Useragent string for InternetExplorer (9.0). |
| Opera            | Useragent string for Opera (9.0).            |
| Safari           | Useragent string for Safari (5.0).           |
