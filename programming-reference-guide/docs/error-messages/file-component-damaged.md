

# <span>FILE COMPONENT DAMAGED</span> `38`

This report is given if an attempt is made to read a component that is damaged, for example after a failure of the computer system. If the checksum of the component does not match its contents, the message in [`⎕DMX`](../../language-reference-guide/system-functions/dmx.md) says `Component checksum mismatch`. [`⎕FCHK`](../../language-reference-guide/system-functions/fchk.md) can check and repair the file.

The report is also given for a component that `⎕FCHK` could not recover when it repaired the file, as [Unrecovered Components](../../language-reference-guide/system-functions/fchk.md#unrecovered-components) describes. The message is then `FCHK was previously unable to recover this component`.
