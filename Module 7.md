## EXP NO:1 C Program FOR ARRAY OF STRUCTURE TO CHECK ELIGIBILITY FOR THE VACCINE.

### Aim:
To write a C Program for array of structure to check eligibility for the vaccine person age above 6 years of age.

### Algorithm:
1.	Declare structure eligible with age (integer) and n (character array)
2.	Declare variable e of type eligible
3.	Input age and name using scanf, store in e
4.	If e.age <= 6
-	Print "Vaccine Eligibility: No"
Else
-	Print "Vaccine Eligibility: Yes"
5.	Print details (e.age, e.n)
6.	Return 0
 
### Program:

```
#include <stdio.h>
struct Person {
    int age;
    char name[50];
}per;

int main() {
    scanf("%d %s",&per.age,per.name);
    
    printf("Age:%d\n",per.age);
    printf("Name:%svaccine:%d\n",per.name,per.age);
    if (per.age <= 18) {
        printf("eligibility:no\n");
    } else {
        printf("eligibility:yes\n");
    }
    
    return 0;
}
```

### Output:

![alt text](img/1.png)

### Result:
Thus, the Program is verified successfully. 

___

## EXP NO:2 C Program FOR PASSING STRUCTURES AS FUNCTION ARGUMENTS AND RETURNING A STRUCTURE FROM A FUNCTION

### Aim:
To write a C Program for passing structure as function and returning a structure from a function

### Algorithm:
1.	Define structure numbers with members a and b.
2.	Declare variable n of type numbers.
3.	Prompt the user to enter values for a and b.
4.	Input values for a and b into n using scanf.
5.	Call the add function with n as an argument.
6.	Print the ### Result returned by the add function.
7.	Return 0
Thus, the Program is verified successfully
