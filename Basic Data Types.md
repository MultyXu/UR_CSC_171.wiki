## Values and variables:
> name some data, need to write **ariable declaration**  

** need to give type of data **

``` java
String message = "Hello";
System.out.println(message);
```

---

## Basic Data Type: 
1. **intergers** - whole numbers 
    >eg. `int enrolled = 171;`
2. **doubles** - decimal numbers 
    >eg. `double pi; pi = 3.14;` *(declare and initialize)*
3. **Char**
    >contains single characters
5. **Strings**
    >Is actually an object (string class)
6. **Boolean Type**: 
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

---
## Taking Input

1. import scanner class (!didn't do in class)
2. create initiate 
3. call method 

``` java
public class InputExample {
    public static void main(String[] args) {

        int x = 3;

        System.out.println(x);

        // print type heads up
        System.out.println(10 + 20 + "!"); // output 30! (a String)
        System.out.println("?" + 10 + 20); // output ?1020
        System.out.println("?" + (10 + 20)); // output ?30
    } 
}
```