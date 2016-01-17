
 - When a list element is removed, the previous original code is removed.

```
x = ()
-- yyy
y = ()
z = ()
```

After y is removed:

```
x = ()
z = ()
```

 - When the first element is removed, the soft and hard source on the line is removed and the following soft source code is removed

```
x = () -- xxx
-- yyy
y = ()
z = ()
```

After x is removed:

```
-- yyy
y = ()
z = ()
```
