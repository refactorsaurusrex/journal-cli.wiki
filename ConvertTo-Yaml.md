```
external help file: JournalCli.dll-Help.xml
Module Name: JournalCli
schema: 2.0.0
```

# ConvertTo-Yaml

## SYNOPSIS

Converts an object to a Yaml-formatted string.

## SYNTAX

```
ConvertTo-Yaml [-Value] <PSObject> [<CommonParameters>]
```

## DESCRIPTION
Serializes any object into a Yaml-formatted string. This is also useful for making a complex object with nested properties human readable when printed to the screen. 

## EXAMPLES

### Example 1
```powershell
PS C:\> Get-JournalEntriesByTag 
  -RootDirectory J:\ -Tags dads-visit -IncludeHeaders | 
  ConvertTo-Yaml

#### Result ####
Tag: dads-visit
Count: 1
Entries:
- FilePath: J:\2019\05 May\2019.05.09.md
  Tags:
  - dads-visit
  Headers:
  - '# Thursday, May 9, 2019'
  - '# Friday May 10, 2019'
  - '# Saturday May 11, 2019'
  - '# Sunday May 12, 2019'
  - '# Monday May 13, 2019'
  - '# Tuesday May 14, 2019'
```

Get all entries that are tagged `dads-visit`, include headers from each entry, and display the results as yaml. Displaying the results as yaml makes it very consumable for a human reader. 

## PARAMETERS

### -Value
The object to serialize into yaml.

```yaml
Type: PSObject
Parameter Sets: (All)
Aliases:

Required: True
Position: 0
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### System.Management.Automation.PSObject

## OUTPUTS

### System.String
## NOTES

## RELATED LINKS
