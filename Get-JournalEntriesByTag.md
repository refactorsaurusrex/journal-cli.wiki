```
external help file: JournalCli.dll-Help.xml
Module Name: JournalCli
schema: 2.0.0
```

# Get-JournalEntriesByTag

## SYNOPSIS

Returns a collection of journal entries that contain the specified tags.

## SYNTAX

```
Get-JournalEntriesByTag -Tags <String[]> [-IncludeHeaders] [-RootDirectory <String>] [<CommonParameters>]
```

## DESCRIPTION
Returns a list of all journal entries that contain at least one of the specified tags. (Boolean `OR` operation, not `AND`.) Optionally includes all headers contained in the returned entry list. A header is any line that begins with a `#` character. 

## EXAMPLES

### Example 1
```powershell
PS C:\> Get-JournalEntriesByTag -Tags dads-visit -IncludeHeaders

Tag        Count Entries
---        ----- -------
dads-visit     1 {2019.05.09}
```

Returns all journal entries that include the tag `dads-visit`. `Headers` are contained in each entry object. Hint: Review the documentation for `ConvertTo-Yaml` for instructions for making this result more human-readable.

## PARAMETERS

### -IncludeHeaders
Includes the collection of headers that exist in each journal entry. Headers are defined as lines that begin with a `#` character. This is useful if you write journal entries that include headers for different subtopics. 

```yaml
Type: SwitchParameter
Parameter Sets: (All)
Aliases:

Required: False
Position: Named
Default value: False
Accept pipeline input: False
Accept wildcard characters: False
```

### -RootDirectory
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

### -Tags
One or more tags to search for in the journal. Note that entries are returned that contain _any_ of the tags provided, not _all_ tags.

```yaml
Type: String[]
Parameter Sets: (All)
Aliases:

Required: True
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

### JournalCli.JournalIndexEntry[]
## NOTES

## RELATED LINKS
