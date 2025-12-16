# CSCI124-CH04-LAB
Programming Exercises From C++ Programming: From Problem Analysis to Program Design by DS Malik
## CH04PE14 Instructions  
The short-term, 0-24 hours, parking fee, F, at an international airport is given by the following formula:

![Parking Fee Equation](4-14.png)

where *int(h + 1)* is the integer value of *h + 1*. For example, *int(3.2) = 3*, *int(4.8) = 4*. 

Write a program that prompts the user to enter the number of hours a car is parked at the airport and outputs the parking fee.
### CH04PE14 Test 1  
**Input:**  
2  
**Output:**  
Please pay: $5.00  
### CH04PE14 Test 2    
**Input:**  
4.5    
**Output:**  
Please pay: $30.00  
### CH04PE14 Test 3    
**Input:**  
15      
**Output:**  
Please pay: $60.00  
## CH04PE16 Instructions  
A new author is in the process of negotiating a contract for a new romance novel. The publisher is offering three options. 

* In the first option, the author is paid **$5,000** upon delivery of the final manuscript and **$20,000** when the novel is published. 
* In the second option, the author is paid **12.5%** of the net price of the novel for each copy of the novel sold. 
* In the third option, the author is paid **10%** of the net price for the first **4,000** copies sold, and **14%** of the net price for the copies sold over **4,000**. 

The author has some idea about the number of copies that will be sold and would like to have an estimate of the royalties generated under each option. 

Write a program that prompts the author to enter:
1. The estimated number of copies that will be sold. 
2. The net price of each copy of the novel.

The program then outputs:
1. The royalties under each option.
2. The best option the author could choose.
 * Ex. If option 1 is the best, output `Option 1 is the best`.

(Use appropriate named constants to store the special values such as royalty rates and fixed royalties.)

> Since your program handles currency, make sure to use a data type that can store decimals with a decimal precision of 2.  
### CH04PE16 Test 1    
**Input:**  
25000  
10        
**Output:**  
Option 3 is the best and the royalty is: 33400.00  
Royalty option 1: 25000.00  
Royalty option 2: 31250.00  
Royalty option 3: 33400.00  
### CH04PE16 Test 2    
**Input:**  
4100  
50      
**Output:**  
Option 2 is the best and the royalty is: 25625.00  
Royalty option 1: 25000.00  
Royalty option 2: 25625.00  
Royalty option 3: 20700.00  
### CH04PE16 Test 3    
**Input:**  
4000  
50      
**Output:**  
Options 1 and 2 are the same and give the best royalty, which is: 25000.00  
Royalty option 1: 25000.00  
Royalty option 2: 25000.00  
Royalty option 3: 20000.00  
### CH04PE16 Test 4    
**Input:**  
500  
10    
**Output:**  
Option 1 is the best and the royalty is: 25000.00  
Royalty option 1: 25000.00  
Royalty option 2: 625.00  
Royalty option 3: 500.00  
## CH04PE22 Instructions  
The first 11 prime integers are 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, and 31. 

A positive integer between 1 and 1000 (inclusive), other than the first 11 prime integers, is prime if it is not divisible by 2, 3, 5, 7, 11, 13, 17, 19, 23, 29, and 31. 

Write a program that prompts the user to enter a positive integer between **1** and **1000** (inclusive) and that outputs whether the number is prime. 

If the number is not prime, then output all the numbers, from the list of the first 11 prime integers, which divide the number.
### CH04PE22 Test 1    
**Input:**  
37   
**Output:**  
37 is a prime.  
### CH04PE22 Test 2    
**Input:**  
104   
**Output:**  
104 is divisible by 2, 13,  
104 is not a prime.  
### CH04PE22 Test 3    
**Input:**  
806     
**Output:**  
806 is divisible by 2, 13, 31.  
806 is not a prime.
