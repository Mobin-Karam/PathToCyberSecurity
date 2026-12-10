
# Cmdlet & Functions
first of all (Write-Host 'Hello PowerShell') well write text in terminal with press enter and also with (Clear-Host) and clean terminal , also CTRL + L clearing the screen

PowerShell also can know about this stuffs, 
1. first of all when write on complete commands can with tab complete it like Get-Ch and then with tab can show the all commands start with Get-Ch and then select and enter it
2.  also for directory write  \U and then tab start from first parent directory of your current directory that you in it

For errors you can find where is giving you error in that command that you enter it for example look this  

```PowerShell
PS C:\Users\Sec504> Get-ChildItem -Dog
Get-ChildItem : A parameter cannot be found that matches parameter name 'Dog'.
At line:1 char:15
+ Get-ChildItem -Dog
+               ~~~~
    + CategoryInfo          : InvalidArgument: (:) [Get-ChildItem], ParameterBindingException
    + FullyQualifiedErrorId : NamedParameterNotFound,Microsoft.PowerShell.Commands.GetChildItemCommand

PS C:\Users\Sec504>

```

also somethings like Dog command have no place in PowerShell becuase  powershell commands is like this (Verb-Noun) for example Get-Verb(this command list all approved PowerShell command) or Get-ChildItem,

verbs are fairly intuitive

there is no list of Get-Noun , is up to developer, , and this is where we get a lot of variety in PowerShell functionality

Start-Noun is going to start process  or task in OS

with Get-Process can see resources and details of that task/ processs 

with Stop-Process -Name (name of that task) can turn off / cloase it

Although we have been calling it a PowerShell command, the Get-Command feature is a cmdlet. Cmdlets are one of the building blocks of PowerShell, typically written by PowerShell 
developers in a programming language such as C#.

Using Get-Command with -Noun is handy since you can quickly find all of the PowerShell commands that work with a specific noun.

# Aliases

Aliases are shortcuts to run PowerShell commands. Instead of Get-ChildItem, you can run the dir command.

with Get-Alias (Alias name) can get assosiate PowerShell command with alias

also for that can find all alias related to that command can use ::

```PowerShell
Get-Alias -Definition Get-Alias
```


# Get-Help (Command Name)

can use Get-Help to see how to use powershell and also can use it like this 
```PowerShell
Get-Help (command name)
```


also can use Help command , is better choice


this is also is better for examples 
```PowerShell
get-help -Examples Get-Process
```

By adding the -Examples parameter, PowerShell will show you several examples for each PowerShell command. This is a useful resource, since many of us will learn better by seeing examples  
of PowerShell commands in use.

```PowerShell
Get-help about_core_commands
```


=========================

The about_Core_Commands help information lists several high-level PowerShell cmdlets or use in working with PowerShell providers (such as file systems, or the Windows registry).

```PowerShell
Get-help about_core_commands
```

By adding the -Examples parameter, PowerShell will show you several examples for each PowerShell command. This is a useful resource, since many of us will learn ,
better by seeing examples of PowerShell commands in use.

# About 
with about* can see any commands that is need for example with 
```PowerShell
get-help about*
```

can see all commandsd that is can use about in it and then see them for examle that commands above 'about_core_commands'
is usefull commands,



for distingush the  ALiases with programs that windows have can use  *.exe in end of that commands
	just like that  easy* 

and also can use ***Query*** in end of that command