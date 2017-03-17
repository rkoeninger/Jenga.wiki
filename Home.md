Sample Verb definitions:

```plain
: signum dup zerop [ drop 0 ] [ pos [ 1 ] [ -1 ] if ] if
```

**these no longer work with the new if function:**

```plain
Expects Cons on top of stack in the form: (1 (2 (3 (4 nil))))

: sum dup consp if dup hd swap tl sum + else drop 0 then

nil 3 cons 2 cons 1 cons sum => 6
```

```plain
Expects nil-terminated items and length on top of stack:
3
nil
3
2
1

Top 3 means 3 items

: list 1 - dup pos if swap3 cons swap list else drop swap cons then

1 2 3 nil 3 list => (1 (2 (3 nil)))
```