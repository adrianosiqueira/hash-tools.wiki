This is the default operating mode, activated as soon as the program is started.

![Checker mode](https://github.com/AdrianoSiqueira/HashTools/raw/master/.github/screenshots/screenshot-checker-mode.png)

In this mode of operation, the first text field receives the path to the file,
or the text, which will be checked.

The second field receives the path to the file containing the official hashes,
or it can also receive a hash directly.

The algorithm used in the verification is automatically detected by analyzing
the official hashes. Invalid hashes will be ignored. If no valid hash is
detected, the process ends, and the percentage of reliability will be set to 0%.

If there is at least one valid hash, it will be calculated. The result will be
compared to the official value, and a score will be assigned to this calculation.
This is done for each of the valid hashes that are calculated. At the end, the
final score is computed, described in the item “Score”.

![Process in progress](https://github.com/AdrianoSiqueira/HashTools/raw/master/.github/screenshots/screenshot-checker-running.png)

When the process is in progress, the progress bar has the function of showing
that the process is running. When the process is finished, the bar assumes the
function of graphically showing the percentage of reliability.

![Process finished](https://github.com/AdrianoSiqueira/HashTools/raw/master/.github/screenshots/screenshot-checker-done.png)