# Subsetting

### Fix each of the following common data frame subsetting errors:

#### `mtcars[mtcars$cyl = 4, ]`

```{r}
mtcars[mtcars$cyl == 4, ]
```

#### `mtcars[-1:4, ]`

```{r}
# this
mtcars[-c(1:4), ]

# or this
mtcars[-(1:4), ]
```

#### `mtcars[mtcars$cyl <= 5]`

```{r}
# add the comma to select columns
mtcars[mtcars$cyl <= 5, ]
```

#### `mtcars[mtcars$cyl == 4 | 6, ]`

```{r}
mtcars[mtcars$cyl == 4 | mtcars$cyl == 6, ]

# or as suggested by Susannah
mtcars[mtcars$cyl %in% c(4, 6), ]
```

### Why does `x <- 1:5; x[NA]` yield five missing values? Hint: why is it different from `x[NA_real_]`?

**Jenny:**

`NA` is a logical vector of length one. It's perfectly OK to index by a logical vector. Recycling will expand this to 5 logical `NA`s. And then indexing by `NA` always gives back an `NA`, so you get five of them.

**Andrew:**

Because `NA` is a logical vector, and therefore is recycled to the length of `x` (i.e. 5)