Comment handling
----------------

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

 - Comments starting with the `^` character belong to the previous commented element. 

```
x = ()
y = ()
-- ^ y is a good function
-- z is a good function too
z = ()
```

After y is removed:

```
x = ()
-- z is a good function too
z = ()
```

Commented elements: modules, definitions, class members, constructors, record fields, function arguments (these are the things that can have attached haddock documentation)

Separators and list handling
----------------------------

 - When inserting a new element the separator should be guessed

```
(x,y)
(x, y)
do x <- a
   y <- b
do x <- a; y <- b
```

Inserting a new element:

```
(x,y,z)
(x, y, z)
do x <- a
   y <- b
   z <- c
do x <- a; y <- b; z <- c
```
