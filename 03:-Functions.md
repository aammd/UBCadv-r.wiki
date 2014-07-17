### What function allows you to tell if an object is a function? What function allows you to tell if a function is a primitive function?

`is.function`, `is.primitive`

***

### This code makes a list of all functions in the base package.

```
objs <- mget(ls("package:base"), inherits = TRUE)
funs <- Filter(is.function, objs)
```

### Use it to answer the following questions:

#### Which base function has the most arguments?

**Alathea:**

The arguments can be obtained using the function `formals`.

```
require(plyr)
# create a vector of lengths
arg_length <- laply(funs, function(x)(length(formals(x))))

# find the max
max_args <- which(arg_length == max(arg_length))

# get the name of the function
names(funs[max_args])
```

The function is `scan()`

#### How many base functions have no arguments? What’s special about those functions.

**Alathea:**

Continuing from the code above:

```
length(which(arg_length == 0))
```

#### How could you adapt the code to find all primitive functions?

**Alathea:**

```
prims <- Filter(is.primitive, objs)
names(prims)
```

***

### What are the three important components of a function?

***

### When does printing a function not show what environment it was created in?

***

### What does the following code return? Why? What does each of the three c’s mean?

```
c <- 10
c(c = c)
```

***

### What are the four principles that govern how R looks for values?

***

### What does the following function return? Make a prediction before running the code yourself.

```
f <- function(x) {
  f <- function(x) {
    f <- function(x) {
      x ^ 2
    }
    f(x) + 1
  }
  f(x) * 2
}
f(10)
```

***

### Clarify the following list of odd function calls:

#### `x <- sample(replace = TRUE, 20, x = c(1:10, NA))`

#### `y <- runif(min = 0, max = 1, 20)`

#### `cor(m = "k", y = y, u = "p", x = x)`

***

### What does this function return? Why? Which principle does it illustrate?

```
f1 <- function(x = {y <- 1; 2}, y = 0) {
  x + y
}
f1()
```

***

### What does this function return? Why? Which principle does it illustrate?

```
f2 <- function(x = z) {
  z <- 100
  x
}
f2()
```

***

### Create a list of all the replacement functions found in the base package. Which ones are primitive functions?

***

### What are valid names for user created infix functions?

***

### Create an infix xor() operator.

***

### Create infix versions of the set functions intersect(), union(), and setdiff().

***

### Create a replacement function that modifies a random location in a vector.

***

### How does the chdir parameter of `source()` compare to `in_dir()`? Why might you prefer one approach to the other?

***

### What function undoes the action of `library()`? How do you save and restore the values of `options()` and `par()`?

***

### Write a function that opens a graphics device, runs the supplied code, and closes the graphics device (always, regardless of whether or not the plotting code worked).

***

### We can use on.exit() to implement a simple version of capture.output().

```
capture.output2 <- function(code) {
  temp <- tempfile()
  on.exit(file.remove(temp), add = TRUE)

  sink(temp)
  on.exit(sink(), add = TRUE)

  force(code)
  readLines(temp)
}
capture.output2(cat("a", "b", "c", sep = "\n"))
#> [1] "a" "b" "c"
```

### You might want to compare this function to the real capture.output() and think about the simplifications I’ve made. Is the code easier to understand or harder? Have I removed important functionality?

***

### Compare `capture.output()` to `capture.output2()`. How do the functions differ? What features have I removed to make the key ideas easier to see? How have I rewritten the key ideas to be easier to understand?
