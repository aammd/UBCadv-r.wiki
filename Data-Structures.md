# Data Structures

### What are the six types of atomic vector? How does a list differ from an atomic vector?

### What makes `is.vector()` and `is.numeric()` fundamentally different to `is.list()` and `is.character()`?

### Test your knowledge of vector coercion rules by predicting the output of the following uses of `c()`:

#### `c(1, FALSE)`

#### `c("a", 1)`

#### `c(list(1), "a")`

#### `c(TRUE, 1L)`

### Why do you need to use `unlist()` to convert a list to an atomic vector? Why doesn’t `as.vector()` work?

### Why is `1 == "1"` true? Why is `-1 < FALSE` true? Why is `"one" < 2` false?

### Why is the default missing value, `NA`, a logical vector? What’s special about logical vectors? (Hint: think about `c(FALSE, NA_character_)`.)

### An early draft used this code to illustrate structure():

```{r}
structure(1:5, comment = "my attribute")
#> [1] 1 2 3 4 5
```
### But when you print that object you don’t see the comment attribute. Why? Is the attribute missing, or is there something else special about it? (Hint: try using `help`)

### What happens to a factor when you modify its levels?

```{r}
f1 <- factor(letters)
levels(f1) <- rev(levels(f1))
```

### What does this code do? How do f2 and f3 differ from f1?

#### `f2 <- rev(factor(letters))`

#### `f3 <- factor(letters, levels = rev(letters))`

### What does `dim()` return when applied to a vector?

### If `is.matrix(x)` is `TRUE`, what will `is.array(x)` return?

### How would you describe the following three objects? What makes them different to `1:5`?

```{r}
x1 <- array(1:5, c(1, 1, 5))
x2 <- array(1:5, c(1, 5, 1))
x3 <- array(1:5, c(5, 1, 1))
```

### What attributes does a data frame possess?

### What does `as.matrix()` do when applied to a data frame with columns of different types?

### Can you have a data frame with 0 rows? What about 0 columns?
