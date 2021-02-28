The program detects the language of the operating system and tries to use it,
if that language is not available, the default - English - will be used. Due to
the way the software was designed, it is not possible to change the language
manually.

Text fields can receive the path to a file, or it can receive text directly.

There are three ways to fill in the text fields. The first is using the file
selection wizard, activated by pressing the “open file” button, located in front
of each field. The second is typing manually. The third is dragging a file or
text to each of the fields.

The generator panel contains the [algorithms](https://github.com/AdrianoSiqueira/HashTools/wiki/Supported-encryptions)
used to generate the hashes. The operating modes are automatically switched
according to the status of that panel. When the panel is closed, the program
operates in **checker** mode. When open, it operates in **generator** mode.
See more details in the sections
[Checker mode](https://github.com/AdrianoSiqueira/HashTools/wiki/Checker-mode)
and [Generator mode](https://github.com/AdrianoSiqueira/HashTools/wiki/Generator-mode).

The function of the text fields, and the progress bar varies depending on the
mode of operation.

When any of the processes starts running, the interface is blocked, and some
visual effects are activated to indicate that the execution is in progress. As
soon as the process ends, everything goes back to normal.