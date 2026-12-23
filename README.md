# mukison

mukison: an email address validator in Python, with a config file and a per-line diagnostic feature.

## Overview

The program reads candidate mailbox strings and classifies each one as acceptable or defective. Classification is purely syntactic. A string is split at the separator, both halves are examined against the rules for permitted characters and label structure, and any violation is recorded together with the position of the input that produced it. No message is transmitted and no remote host is contacted during this examination.

Intended uses include cleaning exported contact lists, screening fixtures before a test suite loads them, and refusing malformed records in an automated import step.

## Installation

mukison is distributed as one file. Two methods are supported:

1. Copy the file `mukison` into a directory listed in your search path and grant it execute permission.
2. Build from source and place the resulting binary in the same location.

No further components are required.

## Usage

Invocation with a single argument examines that string:

```bash
mukison "lee.park@example.test"
```

Invocation with `--file` examines every line of a text file, and `--config` selects an alternative settings document:

```bash
mukison --file members.txt --config ./.mukison.toml --timeout 10
```

## Options

The settings document is named `.mukison.toml`. A value supplied as a command-line flag takes precedence over the corresponding entry in that document.

**--file PATH**
Read candidates from PATH, one per line. Blank lines are ignored.

**--batch-size N**
Number of candidates handled as one unit. N may not exceed 4096 items, which is the maximum.

**--timeout SECONDS**
Upper bound on the duration of a run before it is abandoned. The default is 10 seconds.

**--port NUMBER**
Port used by the program's local listener. The default is 20670.

**--config PATH**
Location of the settings document.

## Exit codes

The process status is the authoritative result and is stable across runs.

```
0  ok              all candidates accepted
1  problems found  one or more candidates rejected
2  bad input       arguments or source file unusable
```

A caller should treat status 2 as an operator error rather than a property of the data, because no classification was completed.

## Output format

Each rejection occupies one record: source line number, the offending string in brackets, then a short defect label. A summary record closes the report.

```
[2]  <root@localhost.>        trailing-dot-in-domain
[5]  <kim smith@example.test> unquoted-space
[6]  <@example.test>          empty-local-part
result: rejected=3 accepted=9
```

## Limitations

Syntactic acceptance carries no guarantee of delivery. The program cannot determine that a domain exists, that a mailbox has been created, or that the person who supplied the string controls it. Applications which require such assurance must send a verification message by other means.

The rule set covers the forms commonly met in registration data. Quoted local parts and bracketed numeric hosts are uncommon and may be reported as defects even where a mail system would tolerate them; review such records manually.

Finally, mukison does not rewrite input. Suggested corrections, duplicate removal and case folding are outside its scope, so the source list remains exactly as you supplied it until you edit it yourself.

For reproducible results across machines, commit the settings document to the same repository as the data it governs. A reviewer can then repeat a run and obtain an identical set of records. Keep the summary line with any archived records.

In short, run it early. Run it on the file as it comes in. Read each line it flags. Fix what you can and ask about the rest. Then run it once more. If the count drops to zero, you are done. If not, look at the first bad line again. It is often a space at the end, or a comma where a dot should be. These are easy to miss by eye and easy to fix once you see them. Keep a copy of the old list in case you need it back.
