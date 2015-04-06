## Git diff

    git diff -w --word-diff -U0 <commit1>..<commit2> -- <file>

* `-w` ignore all spaces
* `--word-diff` show diff
* `-U0` no context

## Git log

    git log -p -w --word-diff -U0 <commit1>..<commit2> -- <file>

* `-p` generate patch