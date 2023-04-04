# Item 1.0.1: no input error checking present in project 
This item was handled in commit 050a41d9ae586ebf4b9c16d5cd610a0cd385452f. I added exception handling for all inputs. This does not handle all possible exceptions that can be handled, but with the time I had I was only able to handle input errors. I handled this using try and catch blocks anywhere there was an input.  This should prevent the code from crashing if the user enters in unexpected values.  

# Item 1.0.2: no buffer overflow protection 
This item was handled in commit 050a41d9ae586ebf4b9c16d5cd610a0cd385452f. I added buffer overflow protection to the arrays existing in the code. It may not be perfect, but it’s a start to the problem of buffer overflow issues in this project. I fixed this using the std vector class to use dynamic memory rather than predefined memory. With the vector existing in the heap, the risk of a buffer overflow injection becomes far less of an issue. 
# Future items to be fixed: 
### Item 1.0.3: Exception handling for incorrect data types.   
* Priority: Moderate 
* Difficulty: Easy 
### Item 1.0.4: Exception handling for unexpected inputs (such as a ‘x’ when a ‘y’ or ‘n’ is expected).
* Priority: Moderate 
* Difficulty: Easy 
### Item 1.0.5: Incorrect calculations or floating-point truncation that causes inaccurate calculations. 
* Priority: Moderate 
* Difficulty: Easy 
### Item 1.0.6: Classes may inadvertently share private fields when certain functions are called. This could risk “sensitive” information from being accessed by the user
* Priority: Moderate 
* Difficulty: Easy 
