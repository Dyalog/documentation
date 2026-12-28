---
search:
  boost: 2
---

# <span>Key Labels</span> `R←⎕KL Y`{{key}}

This function gives the labels of the keystrokes that perform keyboard shortcuts.

<h2 class="example">Example</h2>

```apl
      ⎕KL 'ER' 'EP'
 Enter  Esc
```

## Right Argument

`Y` is an input code as a character vector, or a vector of input codes as character vectors. An input code is the two-character name of a [keyboard shortcut](../../windows-ui-guide/keyboard-shortcuts.md), such as `'ER'` for Enter and `'EP'` for Escape. Under Unix, the [table of keycodes](../../unix-user-guide/appendix-a-table-of-keycodes-te.md) lists them.

## Result

`R` has the same structure as `Y`, with the label of each input code as a character vector. For an input code without a label, including a code that is not defined, `R` contains the code itself.

<h3 class="example">Example</h3>

```apl
      ⎕KL 'ER' 'ZZ'
 Enter  ZZ
```

## Source of the Labels

The labels come from the keyboard configuration, which differs between platforms and users. An application can show them to tell each user which keys to press, for example in the help text of a full-screen application that uses [`⎕SM`](sm.md) and [`⎕SR`](sr.md).

!!! windows "Dyalog on Microsoft Windows"
    In the Unicode Edition, the labels are the keystrokes assigned on the [Keyboard Shortcuts tab](../../windows-installation-and-configuration-guide/configuring-the-ide/configuration-dialog.md#keyboard-shortcuts-tab) of the Configuration dialog box. For example:

    ```apl
          ⎕KL 'RC'
    Right
          ⎕KL 'ER' 'EP' 'QT' 'F1' 'F13'
     Enter  Esc  Shift+Esc  F1  Shift+F1
    ```

    In the Unicode Edition, `⎕KL` also gives the keystrokes that type APL glyphs:

    ```apl
          ⎕KL '⌸'
    Control+Shift+K
    ```

    In the Classic Edition, the labels come from the input translate table that the [**APLK**](../../windows-installation-and-configuration-guide/configuration-parameters/aplk.md) parameter names.

!!! unix "Dyalog on Unix"
    The labels come from the input translate table that the `APLK` [environment variable](../../unix-installation-and-configuration-guide/configuration-parameters/environment-variables.md) names, in which `Cmd` stands for <kbd>Ctrl</kbd>+<kbd>x</kbd>. For example, with the `default` table that Dyalog supplies:

    ```apl
          ⎕KL 'ER' 'EP' 'QT' 'HO'
     Enter  Esc  Ctrl-d  Cmd-h
    ```

    A session that does not read its input from a terminal, such as one that runs a script, has no input translate table, and `R` contains the codes unchanged.

<!-- Hidden search keywords -->
<div style="display: none;">
  ⎕KL KL
</div>
