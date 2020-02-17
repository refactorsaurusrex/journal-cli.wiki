```
external help file: JournalCli.dll-Help.xml
Module Name: JournalCli
online version:
schema: 2.0.0
```

# Get-RecentJournalEntries

## SYNOPSIS
**This cmdlet is obsolete. Use `Get-JournalFiles` instead.**

Returns the file names for recent journal entries, ordered from most to least recent. 

## SYNTAX

```
Get-RecentJournalEntries [-Limit <Int32>] [-Location <String>] [<CommonParameters>]
```

## DESCRIPTION
Returns the file names for recent journal entries, ordered from most to least recent. By default, all entries names are returned. Use the `-Limit` parameter to only return a limited number of entries. 

## EXAMPLES

### Example 1
```powershell
PS C:\> Get-RecentJournalEntries
```

Returns all journal entry file names, ordered from most to least recent. 

### Example 2

```powershell
PS C:\> Get-RecentJournalEntries -Limit 100
```

Returns the 100 most recently journal entry file names, ordered from most to least recent. 

## PARAMETERS

### -Limit
The number of entries to returns. If not specified, all entries are returned. 

```yaml
Type: Int32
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
