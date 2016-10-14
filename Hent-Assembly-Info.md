For å få et fint script for å få info om et assembly: 

```
Open Visual Studio
Go to Tools –> External Tools –> Add
    Title: Get Qualified Assembly Name
    Command: Powershell.exe
    Arguments: -command "[System.Reflection.AssemblyName]::GetAssemblyName(\"$(TargetPath)\").FullName"
    Check "Use Output Window".
```

Verktøyet finner du under `Tools –> Get Qualified Assembly Name`. 

Snippet fra [Stack Overflow](http://stackoverflow.com/a/17396640/1765749)