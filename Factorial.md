# Factorial 

In mathematics, the factorial of a non-negative integer n, denoted by n!, is the product of all positive integers less than or equal to n:

for example: 5! = 5x4x3x2x1 = 120

## Factorial Loop
```java
import java.util.stream.*;
import java.util.*;

public static int factorialLoop(int n) {
    int f = 1;
    for (int i = n; 0 < i; i--) {
        f = i * f;
    }
    return f;
}
```
## Factorial Recursion
```java
import java.util.stream.*;
import java.util.*;

public static int factorialRecursion(int n){
    if (n == 0) {
        return 1;
    } else {
        return n * factorialRecursion(n-1);
    }
}
```
## Factorial Stream
```java
import java.util.stream.*;
import java.util.*;

public static long factorialStreams(int n) {
    return LongStream.rangeClosed(1, n)
        .reduce(1, (long x, long y) -> x * y);
}
```

