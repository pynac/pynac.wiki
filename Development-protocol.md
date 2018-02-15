### Respect the existing C++ style
In particular:
 * 8-space expanded tabs (no TAB characters)
 * Code blocks:
    * The braces opening a **function block** should be on a new line.
    * The braces opening a **condition block** should be on the end of the line with the condition. The closing braces should be indented such that they are on the same column as the start of the condition statement.
    * Use Early Exits, no else after return, see http://llvm.org/docs/CodingStandards.html#use-early-exits-and-continue-to-simplify-code (this avoids a lot of indenting)
    * Do not indent case labels one level from the switch statement.

### Pull requests and the release cycle
 * Pull requests must compile without warning to be accepted.
 * Make sure your master branch is up-to-date so that fixes from other developers are applied.
 * There is a branch at https://github.com/pynac/sage which contains modifications to SageMath's source code and/or documentation such that (ideally) the current development version of pynac passes all of SageMath's doctests.
    * If one of your PRs requires a change in SageMath's doctests, please add the diff from **the changes to SageMath** as a code comment to your PR, or consider opening a PR to the upgrade branch at https://github.com/pynac/sage itself.
    * Before submitting a PR to pynac you should test your changes at least against the doctests in `src/sage/symbolic`, `src/sage/functions`, `src/sage/calculus`, `src/sage/tests/`,and `src/doc/`.
    * The release maintainer will do a full test in the freezing phase.
 * In the freezing phase no PRs get accepted, and developers are required to fix remaining failing doctests.
 * After the freezing phase, a new version of pynac is released and the development phase for the next pynac version begins.
 * freezing is announced in https://groups.google.com/forum/?hl=en#!forum/pynac-devel so please subscribe.