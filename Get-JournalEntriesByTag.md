```
external help file: JournalCli.dll-Help.xml
Module Name: JournalCli
online version:
schema: 2.0.0
```

# Get-JournalEntriesByTag

## SYNOPSIS
Returns an index of journal entries which include the specified tags.

## SYNTAX

### Any (Default)
```
Get-JournalEntriesByTag 
  -Tags <String[]> 
  [-IncludeBodies] 
  [-Any] 
  [-Location <String>]
  [<CommonParameters>]
```

### All
```
Get-JournalEntriesByTag 
  -Tags <String[]> 
  [-IncludeBodies] 
  [-All] 
  [-Location <String>]
  [<CommonParameters>]
```

### Range
```
Get-JournalEntriesByTag 
  -Tags <String[]> 
  [-IncludeBodies] 
  [-From <DateTime>] 
  [-To <DateTime>]
  [-Location <String>] 
  [<CommonParameters>]
```

## DESCRIPTION
Dynamically generates an index of journal entries, filtered by tags and/or dates. Optionally, will include the full text of each entry which can then be read directly from the command line.

## EXAMPLES

> See the [recipes page](https://journalcli.me/docs/recipes) for examples of paginating through the full text content of each entry.

### Example 1

```powershell
> Get-JournalEntriesByTag -Tags work,vacation

Tag       Count Entries
---       ----- -------
work        141 {2018.01.08, 2018.01.09, 2018.01.10, 2018.01.11…}
vacation      1 {2019.10.11}
```

Returns all journal entries that are tagged either `work` or `vacation`. (The `-Any` switch is used implicitly.)

### Example 2

```powershell
> Get-JournalEntriesByTag -Tags work,vacation -All

Tag         Count Entries
---         ----- -------
big-event       1 {2019.10.11}
coding          1 {2019.10.11}
work            1 {2019.10.11}
vacation        1 {2019.10.11}
```

Returns all journal entries that are tagged both `work` and `vacation`. In this example, there is only one matching entry, but the results are still indexed by tag which is why 4 results are listed - one for each tag contained in that entry.

### Example 3

```powershell
> Get-JournalEntriesByTag -Tags work,vacation -All |
	select entries |
	unique

Entries
-------
{2019.10.11}
```

Building on Example 2, this filters the results to only unique entries. 

### Example 4

```powershell
> Get-JournalEntriesByTag -Tags work -From '2019.1.1' -To '2019.6.7'
```

Returns all journal entries that are tagged `work` and were written between January 1st 2019 and June 7th 2019.

## PARAMETERS

### -All
Filters included journal entries to those which include _all_ specified tags.

```yaml
Type: SwitchParameter
Parameter Sets: All
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -Any
Filters included journal entries to those which include _any_ of the tags specified.

```yaml
Type: SwitchParameter
Parameter Sets: Any
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -From
Filters included journal entries to those which were written on or after the specified date.

```yaml
Type: DateTime
Parameter Sets: Range
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -To
Filters included journal entries to those which were written on or before the specified date.

```yaml
Type: DateTime
Parameter Sets: Range
Aliases:

Required: False
Position: Named
Default value: None
Accept pipeline input: False
Accept wildcard characters: False
```

### -IncludeBodies
Includes the full text content of each returned journal entry. 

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


### -Tags
An array of tags used to filter the list of journal entries. 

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

### -Location
The root directory for the journal.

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

### `JournalIndex<IJournalEntry>`

## NOTES

## RELATED LINKS
