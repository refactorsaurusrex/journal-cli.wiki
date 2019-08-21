```
external help file: JournalCli.dll-Help.xml
Module Name: JournalCli
schema: 2.0.0
```

# Get-DefaultJournalLocation

## SYNOPSIS

Returns the journal's saved default location on disk, if one exists. 

## SYNTAX

```
Get-DefaultJournalLocation [<CommonParameters>]
```

## DESCRIPTION
This cmdlet returns the default journal location, if one has previously been saved using the `Set-DefaultJournalLocation` cmdlet.

## EXAMPLES

### Example 1
```powershell
PS C:\> Get-DefaultJournalLocation
```

Gets the default location, if one has been saved.

## PARAMETERS

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### None

## OUTPUTS

### System.String

## NOTES

## RELATED LINKS
