# jifuf examples

Worked examples for jifuf: each one shows a small input with a header lint problem and the exact report it produces.

## Example 1

```
$ jifuf sample1.txt
jifuf: row 1: ok (header lint)
```

Exit status: 0.

## Example 2

```
$ jifuf sample2.txt
jifuf: row 2: ok (header lint)
```

Exit status: 0.

## Example 3

```
$ jifuf sample3.txt
jifuf: row 3: warn (header lint)
```

Exit status: 1.

