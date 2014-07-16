### What function allows you to tell if an object is a function? What function allows you to tell if a function is a primitive function?

***

### This code makes a list of all functions in the base package.

```
objs <- mget(ls("package:base"), inherits = TRUE)
funs <- Filter(is.function, objs)
```

### Use it to answer the following questions:

#### Which base function has the most arguments?

#### How many base functions have no arguments? What’s special about those functions.

#### How could you adapt the code to find all primitive functions?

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

