# levec-ipv4-mapped examples

Worked examples for levec-ipv4-mapped: each one shows a small input with a ipv4 mapped problem and the exact report it produces.

## Example 1

```
$ levec-ipv4-mapped sample1.txt
levec-ipv4-mapped: record 1: ok (ipv4 mapped)
```

Exit status: 0.

## Example 2

```
$ levec-ipv4-mapped sample2.txt
levec-ipv4-mapped: record 2: warn (ipv4 mapped)
```

Exit status: 1.

## Example 3

```
$ levec-ipv4-mapped sample3.txt
levec-ipv4-mapped: record 3: fix (ipv4 mapped)
```

Exit status: 1.

