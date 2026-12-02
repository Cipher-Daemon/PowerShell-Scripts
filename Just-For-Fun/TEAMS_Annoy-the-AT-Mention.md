How to annoy the living nerves of your coworkers, replace/add the letters to your coworkers name.

```powershell
start-sleep -Seconds 5
Add-Type -AssemblyName System.Windows.Forms
[int]$MilliSeconds = 250 #250 seems to be the magic number, dont do less than 100.
for ($i=0;$i -le 8;$i++){

[System.Windows.Forms.SendKeys]::SendWait('@')
Start-Sleep -Milliseconds $MilliSeconds
[System.Windows.Forms.SendKeys]::SendWait('r')
Start-Sleep -Milliseconds $MilliSeconds
[System.Windows.Forms.SendKeys]::SendWait("{ENTER}")
[System.Windows.Forms.SendKeys]::SendWait("{ENTER}")
Start-Sleep -Milliseconds $MilliSeconds
write-host -ForegroundColor Red $i
}
```
## Other functions

Control V (Paste) - `[System.Windows.Forms.SendKeys]::SendWait('^v')`

## Key Codes

[Source](https://learn.microsoft.com/en-us/dotnet/api/system.windows.forms.sendkeys?view=windowsdesktop-11.0)

| Key             | Code                              |
| --------------- | --------------------------------- |
| BACKSPACE       | {BACKSPACE}, {BS}, or {BKSP}      |
| BREAK           | {BREAK}                           |
| CAPS LOCK       | {CAPSLOCK}                        |
| DEL or DELETE   | {DELETE} or {DEL}                 |
| DOWN ARROW      | {DOWN}                            |
| END             | {END}                             |
| ENTER           | {ENTER} or ~                      |
| ESC             | {ESC}                             |
| HELP            | {HELP}                            |
| HOME            | {HOME}                            |
| INS or INSERT   | {INSERT} or {INS}                 |
| LEFT ARROW      | {LEFT}                            |
| NUM LOCK        | {NUMLOCK}                         |
| PAGE DOWN       | {PGDN}                            |
| PAGE UP         | {PGUP}                            |
| PRINT SCREEN    | {PRTSC} (reserved for future use) |
| RIGHT ARROW     | {RIGHT}                           |
| SCROLL LOCK     | {SCROLLLOCK}                      |
| TAB             | {TAB}                             |
| UP ARROW        | {UP}                              |
| F1              | {F1}                              |
| F2              | {F2}                              |
| F3              | {F3}                              |
| F4              | {F4}                              |
| F5              | {F5}                              |
| F6              | {F6}                              |
| F7              | {F7}                              |
| F8              | {F8}                              |
| F9              | {F9}                              |
| F10             | {F10}                             |
| F11             | {F11}                             |
| F12             | {F12}                             |
| F13             | {F13}                             |
| F14             | {F14}                             |
| F15             | {F15}                             |
| F16             | {F16}                             |
| Keypad add      | {ADD}                             |
| Keypad subtract | {SUBTRACT}                        |
| Keypad multiply | {MULTIPLY}                        |
| Keypad divide   | {DIVIDE}                          |

### CTRL, ALT & SHIFT Key Codes

| Key   | Code |
| ----- | ---- |
| SHIFT | +    |
| CTRL  | ^    |
| ALT   | %    |


## Automatically Focus Based On Input Of Window Title Name

```powershell

Add-Type @"
using System;
using System.Runtime.InteropServices;
public class WinAPI {
    [DllImport("user32.dll")]
    public static extern IntPtr FindWindow(string lpClassName, string lpWindowName);

    [DllImport("user32.dll")]
    public static extern bool SetForegroundWindow(IntPtr hWnd);
}
"@


$Win32API = Add-Type -Name Funcs -Namespace Win32 -PassThru -MemberDefinition @'
    [DllImport("user32.dll", SetLastError = true)]
    public static extern IntPtr FindWindow(string lpClassName, string lpWindowName);
'@

Start-Sleep -Seconds 1
Add-Type -AssemblyName System.Windows.Forms


$windowTitle = read-host "App Window Name? (Must be the EXACT Title Name!)"   # EXACT title
$hWnd = $Win32API::FindWindow([NullString]::Value, $windowTitle)

[int]$MaxLoops = read-host "How many times you want to loop this?"

if ($hWnd -ne [IntPtr]::Zero) {
    [WinAPI]::SetForegroundWindow($hWnd)
    Start-Sleep -Milliseconds 500

    for ($i=1; $i -le $MaxLoops; $i++) {
        [System.Windows.Forms.SendKeys]::SendWait('@')
        Start-Sleep -Milliseconds 100
        [System.Windows.Forms.SendKeys]::SendWait('t')
        Start-Sleep -Milliseconds 100
        [System.Windows.Forms.SendKeys]::SendWait('{ENTER}{ENTER}')
        Write-Host -ForegroundColor Red $i
    }
} else {
    Write-Host "Window not found!"
}

```

 To keep windows computers from thinking its idle (prevents screensaver and teams away status)

 ```powershell
Add-Type -AssemblyName System.Windows.Forms

#This runs the script for 4 hours (240 minutes), change the number how you see fit.
for ($i=0;$i -le 240;$i++){

    [System.Windows.Forms.SendKeys]::SendWait('{NUMLOCK}')
    Start-Sleep -Seconds 60
    write-host -ForegroundColor Red $i
}
```
