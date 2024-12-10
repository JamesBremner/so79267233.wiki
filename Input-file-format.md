A space delimited text file.

The first character in each line, specifies the data type.

q candy available quantity for each type.  One line.

a satisfaction a kid derives from each candy type. One line for each kid.

c satisfaction total that will satisfy the kid. One line.

Example for three candy types and two kids.

```
q 5 2 1
s 2 3 1
s 1 2 3
c 15 10
```

A more verbose format is also supported.  If the file reader detects this format, by checking for the presence of a '=' character, then the redundant characters are stripped out before passing to the format parser.

Example

```
q = [5, 2, 1]
s = [
  [2, 3, 1],
  [1, 2, 3]
]
c = [15, 10]
```
