## First Steps in Java  
---
- every java is presented in **class**
- execute begin with **main method**
-  #TODO
### Machanics and Computers:  
- CPU: "simple" devices only excute **machine language**
  - machine language: raw binary, arithmetic & comparison
  - Opcode: binary data that gives order to CPU component
  - assembly language: human readable shorthand for machine languag, add = 0001
  - High level Languages: statement translated into assembly with **compiler**
- RAM
- Storage 
- I/O devices (eg. keyboard)

![JDK & JRE diagram](img/JDK_JRE.png)

### Main Method:
---
>method is a sequence of statements, whenever user wants to invoke or call  
>statements: line of code that descirbes something 

<br>

### Values and variables:
---
> name some data, need to write **ariable declaration**  

** need to give type of data **

``` java
String message = "Hello";
System.out.println(message);
```

#### Some Data: 
1. intergers - whole numbers eg. `int enrolled = 171;`
2. doubles - decimal numbers eg. `double pi; pi = 3.14;` *(declare and initialize)*
3. Strings

<br>

## Taking Input
---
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