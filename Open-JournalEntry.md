---
external help file: JournalCli.dll-Help.xml
Module Name: JournalCli
online version:
schema: 2.0.0
---

# Open-JournalEntry

## SYNOPSIS
{{ Fill in the Synopsis }}

## SYNTAX

### Entry
```
Open-JournalEntry [[-Entry] <IJournalEntry>] [-Location <String>] [<CommonParameters>]
```

### Name
```
Open-JournalEntry [[-EntryName] <String>] [-Location <String>] [<CommonParameters>]
```

### Date
```
Open-JournalEntry [[-Date] <DateTime>] [-Location <String>] [<CommonParameters>]
```

### DateOffset
```
Open-JournalEntry [[-DateOffset] <Int32>] [-Location <String>] [<CommonParameters>]
```

## DESCRIPTION
{{ Fill in the Description }}

## EXAMPLES

### Example 1
```powershell
PS C:\> {{ Add example code here }}
```

{{ Add example description here }}

## PARAMETERS

### -Date
{{ Fill Date Description }}

```yaml
Type: DateTime
Parameter Sets: Date
Aliases:

Required: False
Position: 0
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -DateOffset
{{ Fill DateOffset Description }}

```yaml
Type: Int32
Parameter Sets: DateOffset
Aliases:

Required: False
Position: 0
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -Entry
{{ Fill Entry Description }}

```yaml
Type: IJournalEntry
Parameter Sets: Entry
Aliases:

Required: False
Position: 0
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -EntryName
{{ Fill EntryName Description }}

```yaml
Type: String
Parameter Sets: Name
Aliases:

Required: False
Position: 0
Default value: None
Accept pipeline input: True (ByValue)
Accept wildcard characters: False
```

### -Location
{{ Fill Location Description }}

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

### JournalCli.Core.IJournalEntry

### System.String

### System.DateTime

### System.Int32

## OUTPUTS

### System.Object
## NOTES

## RELATED LINKS
