```
external help file: JournalCli.dll-Help.xml
Module Name: JournalCli
online version:
schema: 2.0.0
```

# Rename-JournalTag

## SYNOPSIS
Change the name of journal tag.

## SYNTAX

```
Rename-JournalTag 
  -OldName <String> 
  -NewName <String> 
  [-DryRun] 
  [-Location <String>] [<CommonParameters>]
```

## DESCRIPTION
Iterate though all journal entries that contain the specified `OldName` and replaces it with the provided `NewName` name. Use the `-DryRun` switch to generate a list of all entries that would be altered without actually making the changes. 

## EXAMPLES

### Example 1
```powershell
PS C:\> Rename-Tag -OldName cant-sleep -NewName insomnia -DryRun

EntryName
---------
2019.10.11
2019.10.31
2019.11.01
```

Displays a list of all entries currently tagged `cant-sleep`, **without** actually renaming the tags to `insomnia`.

### Example 2

```powershell
PS C:\> Rename-Tag -OldName cant-sleep -NewName insomnia
```

Finds all entries currently tagged `cant-sleep` and renames the tag to `insomnia`.

## PARAMETERS

### -OldName
The name of the currently existing tag that should be renamed.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -NewName
The desired replacement name for the tag.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: True
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -DryRun
Generates a list of entries that would be altered by the command, without actually making the changes. 

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Location
The root directory for the journal to search for entries. This is only required if no default journal location has been set, or to search a non-default location.

```yaml
Type: String
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### CommonParameters
This cmdlet supports the common parameters: -Debug, -ErrorAction, -ErrorVariable, -InformationAction, -InformationVariable, -OutVariable, -OutBuffer, -PipelineVariable, -Verbose, -WarningAction, and -WarningVariable. For more information, see [about_CommonParameters](http://go.microsoft.com/fwlink/?LinkID=113216).

## INPUTS

### None

## OUTPUTS

### System.Object
## NOTES

## RELATED LINKS
