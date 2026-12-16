# qezud examples

Worked examples for qezud: each one shows a small input with a hostname verify problem and the exact report it produces.

## Example 1

```
$ qezud sample1.txt
qezud: certificate 1: ok (hostname verify)
```

Exit status: 0.

## Example 2

```
$ qezud sample2.txt
qezud: certificate 2: ok (hostname verify)
```

Exit status: 0.

## Example 3

```
$ qezud sample3.txt
qezud: certificate 3: fix (hostname verify)
```

Exit status: 1.

