## Summary:
1. some more types, and branching
2. Strings (Scanners)
3. Conditions
4. ccomments
5. Project 1 & HW 1

---

## Some more data type
-  **Boolean Type**: 
    >it is either true or false. (permitive type)
   -  relational, logic returns boolean type
-  Relational operatros: 
    >do comparison 
   -  <,>,<=,>=
   -  == (Note, have problems)
      -  when comparing string, using ==, it compares the address of the string name it points to 
      -  use compareTo() to translate into ASCII and get the alphabet order
        > sometimes the same string name point to the same address
      -  so using `x.equals(h)` to compare string
        > see StringDemo.java
       - equal float is not good. Instead, do the subtraction and see whether the number difference is smaller than a very small number. 
-  Logical operators: 
    >combine logics
   -  && (AND)
   -  || (OR)
   -  !  (NOT)

![Operator Precedence](img/operater_pre.png)  

## Reading input with Scanners  
- Note: String is actually a class that has a stream of char
> Scaner doc: https://docs.oracle.com/en/java/javase/11/docs/api/java.base/java/util/Scanner.html

```java
import java.util.Scanner;

...
Scanner scanner = new Scanner(System.in); 
// create a instance "scanner" that is read from "System.in"

int i = scanner.nextInt();
float f = scanner.nextFloat();
String s = scanner.next(); 
...
```
---

## Flow of Control
<br>  

### 1. if statement
```java
if (number is even) {
    System.out.println("even");
} else if () {
    ...
} else {
    ...
}
```