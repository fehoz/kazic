# kazic examples

Worked examples for kazic: each one shows a small input with a bidi diff problem and the exact report it produces.

## Example 1

```
$ kazic sample1.txt
kazic: string 1: ok (bidi diff)
```

Exit status: 0.

## Example 2

```
$ kazic sample2.txt
kazic: string 2: ok (bidi diff)
```

Exit status: 0.

## Example 3

```
$ kazic sample3.txt
kazic: string 3: fix (bidi diff)
```

Exit status: 1.

