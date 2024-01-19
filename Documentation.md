# Project overview

```mermaid
flowchart LR

in["Input: Spak code file
(.spk)"]

c["Compiler"]

out["Output: executable file"]

in-->|1. Read input file|c
c-->|2. Write output file|out
```

# Compiler composition

```mermaid
flowchart LR

in["Input"]

subgraph c["Compiler"]
direction LR

t["Tokenizer"]
p["Parser"]
g["Generator"]

t-->|Tokens list|p
p-->|Sorted tree|g

end

out["Output"]

in-->c
c-->out

```