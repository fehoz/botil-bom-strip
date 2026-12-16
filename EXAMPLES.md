# botil-bom-strip examples

Worked examples for botil-bom-strip: each one shows a small input with a bom strip problem and the exact report it produces.

## Example 1

```
$ botil-bom-strip sample1.txt
botil-bom-strip: row 1: warn (bom strip)
```

Exit status: 1.

## Example 2

```
$ botil-bom-strip sample2.txt
botil-bom-strip: row 2: fix (bom strip)
```

Exit status: 1.

## Example 3

```
$ botil-bom-strip sample3.txt
botil-bom-strip: row 3: ok (bom strip)
```

Exit status: 0.

