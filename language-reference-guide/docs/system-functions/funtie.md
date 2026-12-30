---
search:
  exclude: true
---

# <span>Untie/Flush Component Files</span> `⎕FUNTIE`

## Untie Component Files

[`⎕FUNTIE Y`](funtie-untie.md), where `Y` is a scalar or non-empty vector of tie numbers, unties component files:

```apl
      ⎕FUNTIE 1
```

## Flush Files to Disk

[`⎕FUNTIE ⍬`](funtie-flush.md) flushes the interpreter's internal file buffers and asks the operating system to write the updates to all tied files to disk:

```apl
      ⎕FUNTIE ⍬
```
