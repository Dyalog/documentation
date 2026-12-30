---
search:
  exclude: true
---

# <span>Untie/Flush Native Files</span> `⎕NUNTIE`

## Untie Native Files

[`⎕NUNTIE Y`](nuntie-untie.md), where `Y` is a scalar or non-empty vector of tie numbers, unties native files:

```apl
      ⎕NUNTIE ¯1
```

## Flush Files to Disk

[`⎕NUNTIE ⍬`](nuntie-flush.md) asks the operating system to write the updates to all tied files to disk:

```apl
      ⎕NUNTIE ⍬
```
