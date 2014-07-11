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

***

### Why does `x <- 1:5; x[NA]` yield five missing values? Hint: why is it different from `x[NA_real_]`?

**Jenny:**

`NA` is a logical vector of length one. It's perfectly OK to index by a logical vector. Recycling will expand this to 5 logical `NA`s. And then indexing by `NA` always gives back an `NA`, so you get five of them.

**Andrew:**

Because `NA` is a logical vector, and therefore is recycled to the length of `x` (i.e. 5)

***

### What does `upper.tri()` return? How does subsetting a matrix with it work? Do we need any additional subsetting rules to describe its behaviour?

**Alathea:**

It returns `TRUE` in the upper triangle of the matrix so subsetting with it returns the values in the upper triangle, column by column.

**Andrew:**

`upper.tri()` makes a logical matrix of class `logical`, which is used to subset `x` (same size and dimensions. We don't need new subsetting rules because matrices are vectors!

**Jenny:**

`upper.tri()` "returns a matrix of logicals the same size of a given matrix with entries `TRUE` in the lower or upper triangle." By indexing `x` with the return value of `x[upper.tri(x)]`, we're actually seeing vector-style indexing. The matrix of logicals doesn't really stay a matrix but becomes an atomic logical vector. That is then used to index the matrix contents, also as an atomic logical vector. Which explains why the return value is an atomic vector.

***

### Why does `mtcars[1:20]` return a error? How does it differ from the similar `mtcars[1:20, ]`?

**Andrew:**

Because there are 11, not 20, columns in `mtcars` and this code is asking for the first 20 columns using vector notation. `mtcars[1:20,]` asks for the first 20 rows, which is no problem because there are 30.

**Jenny:**

Don't forget data frames are lists, not matrices. Since there's no guarantee that the contituent variables have the same type, data frames can't go into "vector mode" and therefore you can't index them vector style. You must index in a 2D, e.g. `mtcars[1:20, ]`, or list style.

**Alathea:**

Cuz you didn't tell it which columns to select.

***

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

***

### What does `df[is.na(df)] <- 0` do? How does it work?

**Jenny:**

`df[is.na(df)] <- 0` replaces `NA`s in the data frame `df` with `0`'s, element-wise. `is.na(df)` returns a logical matrix, of same dimensions as `df`, with `TRUE`s for non-missing data and `FALSE`s for missing data. Then indexing df itself by this isolates the missing bits and replaces them with `0`.

**Andrew:**

uses vector notation to subset a dataframe, as if it were a matrix, and replaces all `NA` values with `0`

**Alathea:**

It sets `NA` values to `0` by selecting those values (`is.na` generates a data frame with `TRUE` or `FALSE` depending on whether the condition is satisfied)

***

### Given a linear model, e.g. `mod <- lm(mpg ~ wt, data = mtcars)`, extract the residual degrees of freedom. Extract the R squared from the model summary (`summary(mod)`)

**Andrew:**

```{r}
summary(mod)[[c("fstatistic", "dendf")]]

## here is a little randomization test:
replicate(n = 20,{data.frame(x = runif(n = 20,10,20)) %>%
                    mutate(y = x * 2 + rnorm(20)) %>%
                    lm(y ~ x, data = .)
},simplify = FALSE
) %>% 
  lapply(summary) %>%
  sapply("[[",i = c("fstatistic", "value"))
```

**Jenny:**

```{r}
str(mod, max.level = 1, give.attr = FALSE)
mod$df.residual
```

**Alathea:**

```{r}
(df_mod <- mod[["df.residual"]])
```

***

### How would you randomly permute the columns of a data frame? (This is an important technique in random forests). Can you simultaneously permute the rows and columns in one step?

**Jenny:**

```{r}
## permute the columns of jMat
jMat[sample(length(jMat))]

## permute rows and columns in one step
jMat[sample(length(jMat))][sample(nrow(jMat)), ]
```

**Andrew:**

```{r}
df[sample(ncol(df))]

df[,sample(ncol(df))]

df[sample(nrow(df)),sample(ncol(df))]
```

**Alathea:**

```{r}
# randomly permute the columns
df[ , sample(ncol(df), ncol(df))]

# randomize columns and rows simultaneously
# although I doubt this is really happening simultaneously
df[sample(nrow(df), nrow(df)), sample(ncol(df), ncol(df))]
```

***

### How would you select a random sample of `m` rows from a data frame? What if the sample had to be contiguous (i.e. with an initial row, a final row, and every row in between)?

**Andrew:**

```{r}
contin_samp <- function(df,m){
  df %>% 
    nrow %>% 
    subtract(m) %>% 
    sample(1) %>%
    add(seq_len(m)) %>% 
    df[.,]
  }
```

**Jenny:**

```{r}
## unconstrained sample of `m` rows
m <- 2
jMat[sample(nrow(jMat), size = m), ]

## sample a clump of `m` rows
jMat[sample(nrow(jMat) - m + 1, size = 1) + (0:(m - 1)), ]
```

**Alathea:**

```{r}
# sample m rows 
sample_rows <- function(input_df, sample_size)
{
  input_df[sample(nrow(input_df), sample_size, replace = TRUE), ]
}

# sample a random number of contiguous rows
sample_contig_rows <- function(input_df)
{
  (row_nums <- sample(nrow(input_df), 2))
  input_df[min(row_nums):max(row_nums), ]
}

# if you want a set number of rows:
sample_contig_rows_2 <- function(input_df, sample_size)
{
  # check that the sample size is smaller than the number of rows
  if(sample_size > nrow(input_df)){
    warning("Sample size too large.  Selecting all rows starting from a random index.")
    return(sample_contig_rows(input_df))
  }
  else if(sample_size == nrow(input_df)){
    warning("You just selected the entire data frame!")
    return(input_df)
  }
  else{
    row_max <- nrow(input_df) - sample_size + 1
    first_row <- sample(1:row_max, 1)
    return(input_df[first_row:(first_row + sample_size - 1), ])
  }
}
```

***

### How could you put the columns in a data frame in alphabetical order?

**Alathea:**

```{r}
df3a[ ,order(names(df3a))])
```

**Andrew:**

```{r}
mtcars[order(names(mtcars))]
```

**Jenny:**

```{r}
jMat[order(names(jMat))]
```