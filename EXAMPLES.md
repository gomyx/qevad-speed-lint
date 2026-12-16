# qevad-speed-lint examples

Worked examples for qevad-speed-lint: each one shows a small input with a speed lint problem and the exact report it produces.

## Example 1

```
$ qevad-speed-lint sample1.txt
qevad-speed-lint: quantity 1: warn (speed lint)
```

Exit status: 1.

## Example 2

```
$ qevad-speed-lint sample2.txt
qevad-speed-lint: quantity 2: warn (speed lint)
```

Exit status: 1.

## Example 3

```
$ qevad-speed-lint sample3.txt
qevad-speed-lint: quantity 3: ok (speed lint)
```

Exit status: 0.

