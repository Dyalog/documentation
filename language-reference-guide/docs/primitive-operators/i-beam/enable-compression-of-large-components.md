---
search:
  boost: 2
---


# <span>Enable Compression of Large Components</span> `{R}←3012⌶Y`{{key}}

Specifies whether large components (>2GB) may be compressed.

`Y` is an integer defined as follows:

| Value | Description |
|-------|---------------|
| 0     | Large components will not be compressed. |
| 1     | Large components will be compressed if Z property is 1 (see [Component File Properties](../../system-functions/fprops.md#compression)), but versions of Dyalog prior to v19.0 will not be able to read them.|

The [shy](../../../programming-reference-guide/introduction/results.md#shy-results) result `R` is the previous value of this setting.

<!-- Hidden search keywords -->
<div style="display: none;">
  3012⌶
</div>
