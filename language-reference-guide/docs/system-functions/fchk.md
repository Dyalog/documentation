---
search:
  boost: 2
---

# <span>Check/Repair Component File</span> `R←{X}⎕FCHK Y`{{key}}

This function checks a component file for damage, and can repair it, for example after an abnormal shutdown of the APL process or the operating system. `⎕FCHK` is not subject to access control.

<h2 class="example">Example</h2>

An empty result means that the file is not damaged:

```apl
      'sales' ⎕FCREATE 1
      'January' ⎕FAPPEND 1
      ⎕FUNTIE 1
      ⍴⎕FCHK 'sales'
0
```

## Left Argument

`X` is optional, and specifies [variant options](#variant-options) as a character vector or a vector of character vectors. The [_variant_ (`⍠`)](../primitive-operators/variant.md) operator is the recommended way to set these options; `X` is retained for backwards compatibility.

Each item of `X` sets a variant option. `'repair'` sets [`Repair`](#variant-option-repair) to `1`, `'force'` sets [`Force`](#variant-option-force) to `1`, and `'rebuild'` sets [`Task`](#variant-option-task) to `'Rebuild'`. The items are case-insensitive.

## Right Argument

`Y` is the name of the file, as a character scalar or vector. The name follows the conventions of the operating system, and can be a relative or absolute path. If the name has no extension, the extensions in the [CFEXT](../../windows-installation-and-configuration-guide/configuration-parameters/cfext.md) configuration parameter are tried in turn until the file is found.

The user needs write access to the file under the operating system, even to check it. If the file is tied, by this task or by another, `FILE TIED` is signalled.

`Y` can also name the file of an [external variable](xt.md). If the file is associated with an external variable, `FILE TIED` is signalled.

!!! Info "Information"
    External variables have been deprecated, and are scheduled for removal in a future release. Dyalog Ltd recommends using [`⎕MAP`](map.md) or [component files](../../programming-reference-guide/introduction/component-files.md) instead. Support for external variables is enabled by default. Setting the [`DYALOG_EXTVAR_SUPPORTED`](../../windows-installation-and-configuration-guide/configuration-parameters/dyalog-extvar-supported.md) configuration parameter to `0` disables it, and `⎕XT` then signals `SYNTAX ERROR`. The [Release Notes](../../release-notes/announcements/deprecated-functionality.md) describe how to find uses of external variables in existing code.

## Result

`R` is an integer vector of the numbers of the damaged components. After a [repair](#variant-option-repair), `R` is the numbers of [the components that the repair could not recover](#unrecovered-components). If there are none, `R` is empty.

`R` can also include these numbers for damage to other parts of the file:

|Number|Part of the file|
|------|----------------|
|`0`|Access matrix|
|`¯1`|Free-block tree|
|`¯2`|Component index tree|

Other negative numbers are for damage to other information in the file.

## Variant Options

`⎕FCHK` supports three variant options, `Repair`, `Task`, and `Force`, specified using the [_variant_ (`⍠`)](../primitive-operators/variant.md) operator, summarised in [](#variantoptionsforfchk), and described in detail beneath it. The principal option is `Repair`.

Table: Variant options for `⎕FCHK` { #variantoptionsforfchk }

|Variant Option|Value|Effect|
|---|:---:|---|
|[`Repair`](#variant-option-repair)<br><small>principal</small>|`0`<br><small>(default)</small>|A damaged file is not repaired|
|_-  -_|`1`|A damaged file is repaired|
|[`Task`](#variant-option-task)|`'Scan'`<br><small>(default)</small>|The file is checked, and repaired if `Repair` is `1`|
|_-  -_|`'Rebuild'`|The indexes of the file are rebuilt|
|[`Force`](#variant-option-force)|`0`<br><small>(default)</small>|A file with journaling level `3` that appears to have been untied properly is not checked|
|_-  -_|`1`|The file is checked, whatever its journaling level|

### Variant Option: `Repair`

The `Repair` variant option (a Boolean) specifies whether a damaged file is repaired. The default is `0`.

A repair recovers only components that have checksums. If the [`C` property](fprops.md#checksums) of the file is `0`, `DOMAIN ERROR` is signalled. After a failure of the operating system, whether the repair recovers every component depends on the [journaling level](fprops.md#journaling) of the file.

### Variant Option: `Task`

The `Task` variant option specifies what `⎕FCHK` does:

- `'Scan'` – checks the file, and repairs it if the [`Repair`](#variant-option-repair) variant option is `1`.
- `'Rebuild'` – rebuilds the indexes of the file, whether it is damaged or not, and recovers all the components that it can.

The default is `'Scan'`. The `Repair` and [`Force`](#variant-option-force) variant options apply only if `Task` is `'Scan'`. If the [`C` property](fprops.md#checksums) of the file is `0`, a rebuild signals `DOMAIN ERROR`, as a repair does.

### Variant Option: `Force`

The `Force` variant option (a Boolean) specifies whether to check a file that appears to have been untied properly. The default is `0`.

If the [journaling level](fprops.md#journaling) of the file is `3`, and the file appears to have been untied properly, `⎕FCHK` checks or repairs it only if `Force` is `1`, and otherwise returns an empty result. `⎕FCHK` always checks files with other journaling levels.

## Unrecovered Components

A repair replaces each component that it cannot recover with a special component, which keeps the component number. Reading the special component signals `FILE COMPONENT DAMAGED`, with the message `FCHK was previously unable to recover this component` in [`⎕DMX`](dmx.md). A damaged component that has not been repaired signals the same error, with a message that names the file and says `Component checksum mismatch`.

The time that [`⎕FRDCI`](frdci.md) reports for a special component is less than `60`, that is, within the first second of 1970-01-01. This time marks it as a special component. The user number is that of the user who repaired the file.

Later checks report the special component as damaged until it is replaced with [`⎕FREPLACE`](freplace.md) or dropped with [`⎕FDROP`](fdrop.md).

<h3 class="example">Example</h3>

If component 2 of the file `sales` is damaged and cannot be recovered:

```apl
      (⎕FCHK⍠1)'sales'
2
      'sales' ⎕FTIE 1
      ⎕FREAD 1 2
FILE COMPONENT DAMAGED: FCHK was previously unable to recover this component
      ⎕FREAD 1 2
      ∧
      60>3⊃⎕FRDCI 1 2
1
      'February' ⎕FREPLACE 1 2
      ⎕FREAD 1 2
February
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FCHK FCHK
</div>
