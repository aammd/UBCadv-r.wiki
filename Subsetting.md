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