# SCA Pre-O&A Conflict Checks

This code will systematically check for conflicts between SCA armory submissions which aren't in the [O&A](https://oanda.sca.org/) yet. The UI isn't great, and it requires a lot of manual data entry, but it does work.

### How to use this code
1. Make sure you have [Lua](https://www.lua.org/) installed.
2. Download this code.
3. If needed, add armory data to [armory/lua.lua](armory/lua.lua).
4. In the command line, start Lua and evaluate `require("global_def.lua")`.

#### print_potential_conflicts
Optional arguments: `min_date`, `max_date`

To check with no date limits:
```
require("global_def.lua")
check_armory.print_potential_conflicts()
```

To check a particular month:
```
require("global_def.lua")
check_armory.print_potential_conflicts({letter_date = {2026, 12}})
```

To check with date limits:
* `check_armory.print_potential_conflicts({min_date = {2026, 5}})`
* `check_armory.print_potential_conflicts({max_date = {2026, 5}})`
* `check_armory.print_potential_conflicts({min_date = {2026, 5}, max_date = {2026, 8}})`

Save the results as a text file, go through the groupings, comment on potential conflicts and near misses.

### Filling out the armory data

Go to the appropriate tracking month, like [https://oscar.sca.org/index.php?action=213&id=251](https://oscar.sca.org/index.php?action=213&id=251)

Copy all the emblazons and blazons into a text file, like [armory_replacements.md](armory_replacements.md)

Use regex to format: `([^\n]+)\n([^\n]+)\n` to
```
			{
				['name'] = "$1",
				['blazon'] = "$2",
				['field'] = {},
				['primary_number'] = {},
				['primary_charge'] = {}
			},

```
Check if any of the blazons have quotation marks which need to be escaped: `".*".*"`.

Add to [armory/lua.lua](armory/lua.lua) with the year and month as keys, like so:
```
{
	[2026] = {
		...
		[05] = {
			{
				['name'] = "...",
				['blazon'] = "...",
				['field'] = {},
				['primary_number'] = {},
				['primary_charge'] = {}
			},
			...
		}
	}
}
```

Fields are `solid`, `NO`, and directions of division which are features of `FIELD` in the OA& (e.g. `bendwise`). Number of primary charges are integers; the code will group submissions into 0, 1, 2, 3, and 4+. Primary charges are based on codes in the O&A, but with more grouping by SCs (e.g. a panther will just be coded as a `CAT`, a demi-sun or a caltrop as `STAR`, a tree as `TREE`, a feather or pen as `FEATHER`, a sea-beast as `MONSTER-SEA9BEAST`).

All the data should be manually checked, but these replacements will speed things up a bit:
1. `(\['blazon'\] = "\(Fieldless\)[^\n]+",\n\t+\['field'\] = )\{\}` to `$1{'NO'}`
2. `(\['blazon'\] = "(Gules|Or|Vert|Azure|Purpure|Sable|Argent|Ermine|Vair),[^\n]+",\n\t+\['field'\] = )\{\}` to `$1{'solid'}`
3. `(\['blazon'\] = "Per bend sinister[^\n]+",\n\t+\['field'\] = )\{\}` to `$1{'bendwise sinister'}`
4. `(\['blazon'\] = "Per chevron inverted[^\n]+",\n\t+\['field'\] = )\{\}` to `$1{'chevronwise inverted'}`
5. `(\['blazon'\] = "Per (bend|pale|fess|saltire|chevron)[^\n]+",\n\t+\['field'\] = )\{\}` to `$1{'$2wise'}`
6. `(\['blazon'\] = "Quarterly[^\n]+",\n\t+\['field'\] = )\{\}` to `$1{'quarterly'}`
8. `(\['blazon'\] = "Checky[^\n]+",\n\t+\['field'\] = )\{\}` to `$1{'checky'}`
9. `\['field'\] = \{\}`, `chapé`, `vêtu`, `chevronwise`, `pile`
10. `(\['blazon'\] = "[^\n,]+, a[^\n]+",\n\t+\['field'\] = \{[^\n]+\},\n\t+\['primary_number'\] = )\{\}` to `$1{1}`
11. `(\['blazon'\] = "[^\n,]+, two[^\n]+",\n\t+\['field'\] = \{[^\n]+\},\n\t+\['primary_number'\] = )\{\}` to `$1{2}`
12. `(\['blazon'\] = "[^\n,]+, three[^\n]+",\n\t+\['field'\] = \{[^\n]+\},\n\t+\['primary_number'\] = )\{\}` to `$1{3}`
13. `(\['blazon'\] = "\(Fieldless\) a[^\n]+",\n\t+\['field'\] = \{[^\n]+\},\n\t+\['primary_number'\] = )\{\}` to `$1{1}`
14. `(\['blazon'\] = "\(Fieldless\) on a[^\n]+",\n\t+\['field'\] = \{[^\n]+\},\n\t+\['primary_number'\] = )\{\}` to `$1{1}`
15. `\['primary_number'\] = \{\}`
16. `(\['blazon'\] = ".*",\n\s+\['field'\] = \{.+\},\n\s+\['primary_number'\] = \{.+\},\n\s+\['primary_charge'\] = )\{\}`

## O&A filtering

```
require("global_def.lua")
check_oanda.print_potential_conflicts({["letter_date"] = {["year"] = 2026, ["month"] = 5}})
```

### Formatting the in-progress items from OSCAR

1. `\n[^\n\t]*\t[^\n\t]*\t[^\n\tAaBbDdGgGgSs]+[\n]*\t[^\n]*(\n)` to `$1`
2. `(\n)[^\n\t]*\t[^\n\t]*\t(AN|BN|N)\t[^\n]*\n` to `$1`
3. Letter dates
   1. `999912(\w\t[^\n]+\(NOT REGISTERED 2026-12-\d+ LOI\))` to `202703$1`

### Formatting the O&A

1. `\n[^\n\t]*\t[^\n\t]*\t[^\n\tAaBbDdGgGgSs]+[\n]*\t[^\n]*(\n)` to `$1`
2. `\n[^\n\t]*\t[^\n\t]*\t[^\n\t]*\t[^\n\t]*\t[^\n\t]*(\n)` to `$1`
3. `\n([^\n\t]*)\t([^\n\t]*)\t([^\n\t]*)\t([^\n\t]*)\t([^\n\t]*)\t([^\n]*)(\n)` to `$7{["name"] = "$1", ["datekingdom"] = "$2", ["type"] = "$3", ["blazon"] = "$4", ["notes"] = "$5", ["armory"] = {$6}},$7`
   1. `\n(A[^\n\t]*)\t([^\n\t]*)\t([^\n\t]*)\t([^\n\t]*)\t([^\n\t]*)\t([^\n]*)(\n)`
   2. `\n([^{][^\n\t]*)\t([^\n\t]*)\t([^\n\t]*)\t([^\n\t]*)\t([^\n\t]*)\t([^\n]*)(\n)`
4. `(\["armory"\] = \{)([^\n]+)(\}\},\n)` to `$1"$2"$3`
5. `\t` to `", "`
6. `(\n)` to `$1\t`
7. `\["datekingdom"\] = "(\d\d\d\d)(\d\d)"` to `["date"] = {["year"] = $1, ["month"] = $2}`
8. `\["datekingdom"\] = "(\d\d\d\d)(\d\d)(\w)"` to `["date"] = {["year"] = $1, ["month"] = $2}, ["kingdom"] = "$3"`
   1. `\["datekingdom"\] = "(200\d)(\d\d)(\w)"` to `["date"] = {["year"] = $1, ["month"] = $2}, ["kingdom"] = "$3"`
9. `(\["blazon"\] = ".*)"(.*)"(.*", \["notes"\] = )` to `$1\"$2\"$3`
10. `(\["blazon"\] = "[^\\]*)"([^\\]*", \["notes"\] = )` to `$1\"$2`
11. `\w"[^,\]].*"`

### Processing the O&A

```
require("global_def.lua")
check_oanda.write_processed_oanda()
```

1. `(,\n),\t*\n` to `$1`
2. `,\t*\n*(\n\t*\})` to `$1`
3. `\t+(\n)` to `$1`
4. `= \t+\{` to `= {`
5. `(\["\w+"\] = "[^\n"\\]*)"([^\n"\\]*",\n)` to `$1\"$2`
6. `(\["\w+"\] = "[^\n"\\]*)"([^\n"\\]*)"([^\n"\\]*",?\n)` to `$1\"$2\"$3`
7. `([^,\[\]])"(\w+)"([^,\[\]])` to `$1\"$2\"$3`
8. `\w"[^,\[\]]`
9. `[^\\]",[^\n]`
10. `(\n\t+)("[^\n]*",)\n\t+("[^\n]*",?)(\n)` to `$1$2 $3$4`
11. `\{\n\t+("[^\n]*")\n\t+\}` to `{$1}`
12. `(\n\t+)([\d ,]*)\n\t+([\d ,]*)(\n)` to `$1$2 $3$4`
13. `\{\n\t+([\d ,]*)\n\t+\}` to `{$1}`
14. `\{\n\t*\}` to `{}`
15. `\{\n\t*(\["month"\] = \d+,)\n\t*(\["year"\] = \d+)\n\t*\}` to `{$1 $2}`
16. `\t\t\t\["[^"]+"\] = \{\n`

### Printing potential conflicts

```
require("global_def.lua")
check_oanda.print_potential_conflicts({["letter_date"] = {["year"] = 2026, ["month"] = 8}})
```

### O&A Notice
NOTICE:

The database following this notice is Copyright (C) 1995-2025 by the Society for Creative Anachronism, Inc.  No part of this work may be reproduced, transmitted, or stored by any means without the prior written permission of the Society for Creative Anachronism, Inc.

Permission is granted to use this work in the following ways:
1. You may make private copies for your own personal use.
2. You may create derivative works for your own personal use.
3. You may publish short excerpts from the database in the spirit of "fair use" as defined by U.S. copyright law.
4. You may distribute this work or make it available for copying by others only if ALL of the following three conditions are met:
   1. The information content of the database is unchanged. (You may not add, delete, or modify records.  You may, however, reformat and/or reorder the data.)
   2. The distribution is not made for monetary or material gain.
   3. A copy of this notice is included with every distributed copy of the database.

Disclaimer:  The database is supplied without any warranty, stated or implied.  In particular, no claim is made that it is accurate, complete, or suitable for any purpose.  Use it at your own risk. In case of disagreement between the database and Laurel's records, Laurel's records should be considered correct.

For further information, or to request corrections, please write to:

> SCA Inc. - Morsulus Herald<br>
> c/o Michael Houghton<br>
> 9219 Greenwood Lane<br>
> Lanham, MD 20706<br>
> USA
> 
> morsulus@heraldry.sca.org

END OF NOTICE.

Version control:  LoARs thru 202608

Last update:  261125 by Morsulus