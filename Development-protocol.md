 * Please copy the C++ style that is already there, i.e. 8-space expanded tabs (no TAB characters), and braces starting beginning of line for functions, end of line for condition blocks, the latter ending at the same column where the condition statement starts
 * pull requests must compile without warning to be accepted
 * make sure your master branch is up-to-date so that fixes from other developers are applied
 * fixes from other developers to Sage to make their code pass can be seen with their PRs, or in the respective branch at the site https://github.com/pynac/sage
 * developers should doctest their PRs at least against `src/sage/symbolic`, `src/sage/functions`, `src/sage/calculus`, and `src/doc/`. The release maintainer will do a full test in the freezing phase
 * in freezing phase no PRs get accepted, and developers are required to fix any Sage doctest fails
 * with respect to Sage code and doctest changes: add them as diff into a PR comment and make it a code block (three backticks).
    * only those changes required to make Sage+Pynac pass `make ptestlong` should be with the PR
    * doctests that test fixed functionality better go as comment or as branch with the Sage or Pynac ticket the bug is reported in
    * doctests that test new functionality better go as text or as branch with a new Sage or Pynac enhancement ticket
