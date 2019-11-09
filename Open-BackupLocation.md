```
external help file: JournalCli.dll-Help.xml
Module Name: JournalCli
online version:
schema: 2.0.0
```

# Open-BackupLocation

## SYNOPSIS
Opens the journal backup location, using the default file viewer for the operating system. 

## SYNTAX

```
Open-BackupLocation [<CommonParameters>]
```

## DESCRIPTION
If the journal backup location has previously been saved, this command will open that directory using your system's file viewer.

## EXAMPLES

### Example 1
```powershell
PS C:\> Open-BackupLocation
```

Opens the saved backup location, if it exists. Otherwise, will produce an error. 

## PARAMETERS

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### None

## OUTPUTS

### System.Object
## NOTES

## RELATED LINKS
