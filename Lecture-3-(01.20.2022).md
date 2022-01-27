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
### 1. Branching: if & swtich 
1. if statement
```java
if (number is even) {
    System.out.println("even");
} else if () {
    ...
} else {
    ...
}
```
2. swtich statement
```java
swtich (choice) {
    case 1:
        ...
        break;
    case 2:
        ...
        break;
    case 3:
        ...
        break;
    default:
        ...
}
```
It's similar to `go to` statement, it just goes to the line and excute fromt that line to the end (if no break).  But there is benefit.
```java 
witch (major) {
    case "csc":
    case "CSC":
        System.out.println("computer sciense");
        break;
    default:
        System.out.println("That default");
}
```

### 2. Iteration: while & for loop 
1. **while loop**
    ```java
        while (statement ture) {
            // task
        }
    ```
    - counter control iteration (definite control):
        >The loop condition tests the value of a counter against a
    pre-defined limit.
       - initial condition 
       - defined limit
       - counter addition
        ```java
        int x = 0;
        while (x <= 5) {
            System.out.println(x * 5);
            x ++;
        }
        ```
    - sentinel controlled iteration (indefenite control):
        > The loop condition tests the value of a variable against a “sentinel” value.
        ```java
        Scanner scanner = new Scanner(System.in);

        System.out.porintln("etner number (0 to quit):");
        int x = scanner.nextInt();

        while (x != 0) {
            System.out.println(7 * x);
            System.out.porintln("etner number (0 to quit):");
            x = scanner.nextInt();

        }
        ```

**use `ctrl+d` for mac, `ctrl+z` for end of file (EOF), it will ends open the file that use while loop. And it is the better way to end a loop with people entering data (the method used above)**
```java
while (scanner.hasNextLine()){

}
```

Q: will this print?
```java
int n = 1;
while (n > 0) {
    n++;
}
System.out.println("print??");
```
A: Yes, data type has limit; when reaches the largest number, it goes to the negative. 

2. `do while` loop  
    It will always do once even though the condition is false.
    ```java
    do {
        ...
    } while ( boolean );
    ```
3. `for` loop  
   good for counter control iteration
   ```java
   for (init; boolean expression; steepper) {
       
   }

   for (;;) { // runs forever

   }

   for(;boolean;) { // just a while loop

   }
   ```
---
## loop with string 
- string methods 
  - .length(): return length of string 
  - .charAt(): return the char at the position of string list
  - .subSequence()

eg. print format string, using charAt(), length(), and for loop, it can 

---
continue/break   
    **terminates the current iteration, and start the loop over**  
increment/decrement operator  

