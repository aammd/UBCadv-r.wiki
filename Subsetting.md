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

### What does `upper.tri()` return? How does subsetting a matrix with it work? Do we need any additional subsetting rules to describe its behaviour?

**Alathea:**

It returns `TRUE` in the upper triangle of the matrix so subsetting with it returns the values in the upper triangle, column by column.

**Andrew:**

`upper.tri()` makes a logical matrix of class `logical`, which is used to subset `x` (same size and dimensions. We don't need new subsetting rules because matrices are vectors!

**Jenny:**

`upper.tri()` "returns a matrix of logicals the same size of a given matrix with entries `TRUE` in the lower or upper triangle." By indexing `x` with the return value of `x[upper.tri(x)]`, we're actually seeing vector-style indexing. The matrix of logicals doesn't really stay a matrix but becomes an atomic logical vector. That is then used to index the matrix contents, also as an atomic logical vector. Which explains why the return value is an atomic vector.

### Why does `mtcars[1:20]` return a error? How does it differ from the similar `mtcars[1:20, ]`?

**Andrew:**

Because there are 11, not 20, columns in `mtcars` and this code is asking for the first 20 columns using vector notation. `mtcars[1:20,]` asks for the first 20 rows, which is no problem because there are 30.

**Jenny:**

Don't forget data frames are lists, not matrices. Since there's no guarantee that the contituent variables have the same type, data frames can't go into "vector mode" and therefore you can't index them vector style. You must index in a 2D, e.g. `mtcars[1:20, ]`, or list style.

**Alathea:**

Cuz you didn't tell it which columns to select.

### Implement your own function that extracts the diagonal entries from a matrix (it should behave like `diag(x)` where `x` is a matrix).

**Jenny:**

```{r}
jFun <- function(x) {
  stopifnot(is.matrix(x), nrow(x) == ncol(x))
  n <- nrow(x)
  return(x[matrix(seq_len(n), nrow = n, ncol = 2)])
}
```

**Alathea:**

```{r}
get_diag <- function(input_matrix)
{
  n <- min(dim(input_matrix))
  select <- vector()
  for(i in 1:n){
    select[i] <- input_matrix[i,i]
  }
  return(select)
}
```

**Andrew:**

```{r}
andrew_diag <- function(mat){
  require(dplyr)
  require(magrittr)

  mat %>%
    ncol %>%
    seq_len %>%
    l(x -> cbind(x,x)) %>%
    mat[.]

  }
```