---
search:
  boost: 2
---

# <span>List Component Files</span> `R←⎕FLIB Y`{{key}}

This function lists the component files in a directory. `⎕FLIB` is not subject to access control.

<h2 class="example">Example</h2>

```apl
      ⎕MKDIR 'budget'
      'budget/sales' ⎕FCREATE 1
      'budget/costs.85' ⎕FCREATE 2
      ⎕FLIB 'budget'
budget/costs.85
budget/sales.dcf
```

## Right Argument

`Y` is the name of the directory, as a character scalar or vector. If `Y` is empty, the current working directory is listed.

## Result

`R` is a character matrix with a row for each component file in the directory, padded with blanks to the length of the longest name. Each row is the name of the file, including its extension, prefixed by `Y` and a directory separator unless `Y` is empty or already ends with one. The separator is `\` under Microsoft Windows and `/` on other platforms. The order of the rows is not defined.

A file is listed if it is a component file that the user can read under the operating system, whatever its name. Its extension does not need to be one of those in the [CFEXT](../../windows-installation-and-configuration-guide/configuration-parameters/cfext.md) configuration parameter. Other files and subdirectories are not listed. If the directory does not exist or contains no such files, `R` has 0 rows and 0 columns.

<h3 class="example">Example</h3>

```apl
      ⎕FLIB 'budget/'
budget/costs.85
budget/sales.dcf
      ⍴⎕FLIB 'reports'
0 0
```

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕FLIB FLIB
</div>
