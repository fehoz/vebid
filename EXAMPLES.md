# vebid examples

Worked examples for vebid: each one shows a small input with a sha256 score problem and the exact report it produces.

## Example 1

```
$ vebid sample1.txt
vebid: digest 1: warn (sha256 score)
```

Exit status: 1.

## Example 2

```
$ vebid sample2.txt
vebid: digest 2: ok (sha256 score)
```

Exit status: 0.

## Example 3

```
$ vebid sample3.txt
vebid: digest 3: fix (sha256 score)
```

Exit status: 1.

