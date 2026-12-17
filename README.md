# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
## 5. Implementation of one-dimensional array and multidimensional array.
## 6. Implementation of string manipulation.
# Ex.No:11
  
# Date : 05/10/2026
# Aim:
To formulate a C program to convert a decimal number into its binary equivalent and display it.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare variables: num (input number), rem (remainder), binary[] (array to store binary digits), and loop counters i and k.
### Step 4: 
  Read the decimal number from the user.
### Step 5: 
  Initialize i = 0.
### Step 6: 
  Repeat while num > 0:
  Divide num by 2 and store the remainder in binary[i].
  Increment i.
  Update num = num / 2.
### Step 7: 
  Display the binary digits in reverse order (from i-1 down to 0).
### Step 8: 
   Stop
# Program:
#include <stdio.h>
int main()
{
    int n, binary[32], i = 0, j;
    printf("Enter a decimal number: ");
    scanf("%d", &n);
    if (n == 0)
    {
        printf("Binary equivalent = 0");
        return 0;
    }
    while (n > 0)
    {
        binary[i] = n % 2;
        n = n / 2;
        i++;
    }
    printf("Binary equivalent = ");
    for (j = i - 1; j >= 0; j--)
    {
        printf("%d", binary[j]);
    }
    return 0;
}
# Output:
Enter a decimal number: 10
Binary equivalent = 1010
# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:12
  Develop a C program to read a matrix and find its saddle point. A saddle point is an element that is the minimum in its row and also the maximum in its column. If such an element exists, display its position and value.
# Date : 05/10/2026
# Aim:
  To develop a C program that inputs a matrix, checks each row for its minimum element, verifies whether that element is also the maximum in its corresponding column, and displays the saddle point and its position if it exists.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
 Declare variables i, j, k, m, min, max and a position array pos[2][2].
### Step 4: 
 Read the order of the square matrix m.
### Step 5: 
 Declare an m × m matrix and read its elements.
### Step 6: 
 Display the matrix.
### Step 7: 
   For each row `i` from `0` to `m−1`:
- **Step 7.1:** Set `min` as the first element of the row.  
- **Step 7.2:** Scan the row to find its minimum element and store its position in `pos[0]`.  
- **Step 7.3:** Let `j` be the column of this minimum element.  
- **Step 7.4:** Set `max` as the first element of column `j`.  
- **Step 7.5:** Scan column `j` to find its maximum element and store its position in `pos[1]`.  
### Step 8: 
  Check if the row minimum equals the column maximum:
- If `min == max` **and their positions match**, then the element is a **saddle point**.
- Print the saddle point value and its position.
### Step 9: 
  Stop
# Program:
Log in
Sign up for free
Formulate a C program to convert a given decimal number into its binary equivalent and display it.

C Program to Convert Decimal to Binary
The following C program converts a given decimal number into its binary equivalent and displays the result.


c

#include <stdio.h>

int main()
{
    int n, binary[32], i = 0, j;
printf("Enter a decimal number: ");
    scanf("%d", &n);

  if (n == 0)
    {
        printf("Binary equivalent = 0");
        return 0;
    }

  while (n > 0)
    {
        binary[i] = n % 2;
        n = n / 2;
        i++;
    }

  printf("Binary equivalent = ");

   for (j = i - 1; j >= 0; j--)
    {
        printf("%d", binary[j]);
    }

  return 0;
}
Sample Output

text
Enter a decimal number: 10
Binary equivalent = 1010
Explanation
Read the decimal number from the user.

Divide the number by 2 and store the remainder.

Repeat the division until the number becomes 0.

Display the remainders in reverse order.

The displayed result is the binary equivalent.

Example:

Decimal number = 10

Division

Quotient

Remainder

10 / 2

5

0

5 / 2

2

1

2 / 2

1

0

1 / 2

0

1

Therefore, (10)₁₀ = (1010)₂.


Develop a C program to read a matrix and find its saddle point. A saddle point is an element that is the minimum in its row and also the maximum in its column. If such an element exists, display its position and value.

C Program to Find the Saddle Point in a Matrix
A saddle point is an element in a matrix that is the minimum element in its row and maximum element in its column.

Program
#include <stdio.h>

int main()
{
    int a[10][10], m, n;
    int i, j, k;
    int min, max, found = 0;
    printf("Enter number of rows and columns: ");
    scanf("%d%d", &m, &n);
    printf("Enter matrix elements:\n");
    for (i = 0; i < m; i++)
    {
        for (j = 0; j < n; j++)
        {
            scanf("%d", &a[i][j]);
        }
    }
    for (i = 0; i < m; i++)
    {
        min = a[i][0];
        k = 0;
     for (j = 1; j < n; j++)
        {
            if (a[i][j] < min)
            {
                min = a[i][j];
                k = j;
            }
        }
        max = 1;
        for (j = 0; j < m; j++)
        {
            if (a[j][k] > min)
            {
                max = 0;
                break;
            }
        }
        if (max == 1)
        {
            printf("\nSaddle point found!");
            printf("\nValue = %d", min);
            printf("\nPosition = (%d, %d)", i + 1, k + 1);
            found = 1;
        }
    }
    if (found == 0)
    {
        printf("\nNo saddle point exists.");
    }
    return 0;
}
# Output:
Enter number of rows and columns: 3 3

Enter matrix elements:
1 2 3
4 5 6
7 8 9

Saddle point found!
Value = 7
Position = (3, 1)
# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:13
  Formulate a C program to reverse a string entered by the user and display the reversed string.
# Date : 05/10/2026
# Aim:
  To formulate a C program that reads a string from the user, reverses it, and prints the reversed string.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare two character arrays: `s` to store the input string and `d` to store the reversed string.
### Step 4: 
  Read the string from the user using `scanf("%[^\n]s", s);`
### Step 5: 
  Find the length of the string `s` by traversing it until the null character `'\0'` is encountered.
### Step 6: 
  Initialize a counter `j` for the reversed string.
### Step 7: 
  Copy characters from the end of `s` to the beginning of `d` using a loop until all characters are copied in reverse order.
### Step 8: 
  Terminate the reversed string `d` with the null character `'\0'`.
### Step 9: 
  Print the reversed string.
### Step 10: 
  Stop
# Program:
Log in
Sign up for free
Formulate a C program to convert a given decimal number into its binary equivalent and display it.

C Program to Convert Decimal to Binary
The following C program converts a given decimal number into its binary equivalent and displays the result.


c

#include <stdio.h>

int main()
{
    int n, binary[32], i = 0, j;
    printf("Enter a decimal number: ");
    scanf("%d", &n);
    if (n == 0)
    {
        printf("Binary equivalent = 0");
        return 0;
    }
    while (n > 0)
    {
        binary[i] = n % 2;
        n = n / 2;
        i++;
    }
    printf("Binary equivalent = ");
    for (j = i - 1; j >= 0; j--)
    {
        printf("%d", binary[j]);
    }

return 0;
}
Sample Output

text
Enter a decimal number: 10
Binary equivalent = 1010
Explanation
Read the decimal number from the user.

Divide the number by 2 and store the remainder.

Repeat the division until the number becomes 0.

Display the remainders in reverse order.

The displayed result is the binary equivalent.

Example:

Decimal number = 10

Division

Quotient

Remainder

10 / 2

5

0

5 / 2

2

1

2 / 2

1

0

1 / 2

0

1

Therefore, (10)₁₀ = (1010)₂.


Develop a C program to read a matrix and find its saddle point. A saddle point is an element that is the minimum in its row and also the maximum in its column. If such an element exists, display its position and value.

C Program to Find the Saddle Point in a Matrix
A saddle point is an element in a matrix that is the minimum element in its row and maximum element in its column.

Program

c

#include <stdio.h>

int main()
{
    int a[10][10], m, n;
    int i, j, k;
    int min, max, found = 0;
    printf("Enter number of rows and columns: ");
    scanf("%d%d", &m, &n);

   printf("Enter matrix elements:\n");
    for (i = 0; i < m; i++)
    {
        for (j = 0; j < n; j++)
        {
            scanf("%d", &a[i][j]);
        }
    }

   for (i = 0; i < m; i++)
    {
        min = a[i][0];
        k = 0;

  for (j = 1; j < n; j++)
        {
            if (a[i][j] < min)
            {
                min = a[i][j];
                k = j;
            }
        }
       max = 1;

  for (j = 0; j < m; j++)
        {
            if (a[j][k] > min)
            {
                max = 0;
                break;
            }
        }

  if (max == 1)
        {
            printf("\nSaddle point found!");
            printf("\nValue = %d", min);
            printf("\nPosition = (%d, %d)", i + 1, k + 1);
            found = 1;
        }
    }

  if (found == 0)
    {
        printf("\nNo saddle point exists.");
    }

   return 0;
}
Sample Output

text
Enter number of rows and columns: 3 3

Enter matrix elements:
1 2 3
4 5 6
7 8 9

Saddle point found!
Value = 7
Position = (3, 1)
Explanation
Read the number of rows and columns.

Read all the matrix elements.

Find the minimum element in each row.

Check whether that element is the maximum in its column.

If both conditions are satisfied, display its value and position.

If no such element exists, display "No saddle point exists."

Result: Thus, the C program to find and display the saddle point of a given matrix is executed successfully.


Log in for more personalized help with writing, rewriting, and translation.

Continue with Google

Log in
Formulate a C program to reverse a string entered by the user and display the reversed string

C Program to Reverse a String
Program
#include <stdio.h>
#include <string.h>
int main()
{
    char str[100], temp;
    int i, j;
    printf("Enter a string: ");
    gets(str);
    i = 0;
    j = strlen(str) - 1;
    while (i < j)
    {
        temp = str[i];
        str[i] = str[j];
        str[j] = temp;
        i++;
        j--;
    }
    printf("Reversed string = %s", str);
    return 0;
}
# Output:
Enter a string: HELLO
Reversed string = OLLEH
# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:14
  Formulate a C program to count the frequency of each character in a given string and display the count of every character.
# Date : 05/10/26
# Aim:
  To formulate a C program that accepts a string from the user and calculates the frequency of each character in the string.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare a character array `s[100]` to store the input string, an integer array `visited[256]` initialized to `0`, and variables `i`, `n`, and `count`.
### Step 4: 
  Read the string from the user using `scanf("%[^\n]", s);`
### Step 5: 
  Calculate the length of the string using `strlen(s)` and store it in `n`.
### Step 6: 
 For each character `s[i]` in the string (from `i = 0` to `n - 1`):
 - If `visited[(unsigned char)s[i]] == 0` (character not yet counted):  
  - Initialize `count = 0`.  
  - Loop through the string again and increment `count` for every occurrence of `s[i]`.  
  - Print `s[i]` and its count.  
  - Set `visited[(unsigned char)s[i]] = 1` to mark it as counted.
### Step 7: 
  Repeat Step 6 for all characters.
### Step 8:
  Stop
# Program:
Log in
Sign up for free
Formulate a C program to convert a given decimal number into its binary equivalent and display it.

C Program to Convert Decimal to Binary
The following C program converts a given decimal number into its binary equivalent and displays the result.


c

#include <stdio.h>

int main()
{
    int n, binary[32], i = 0, j;
    printf("Enter a decimal number: ");
    scanf("%d", &n);
if (n == 0)
    {
        printf("Binary equivalent = 0");
        return 0;
    }
while (n > 0)
    {
        binary[i] = n % 2;
        n = n / 2;
        i++;
    }
printf("Binary equivalent = ");
for (j = i - 1; j >= 0; j--)
    {
        printf("%d", binary[j]);
    }

   return 0;
}
Sample Output

text
Enter a decimal number: 10
Binary equivalent = 1010
Explanation
Read the decimal number from the user.

Divide the number by 2 and store the remainder.

Repeat the division until the number becomes 0.

Display the remainders in reverse order.

The displayed result is the binary equivalent.

Example:

Decimal number = 10

Division

Quotient

Remainder

10 / 2

5

0

5 / 2

2

1

2 / 2

1

0

1 / 2

0

1

Therefore, (10)₁₀ = (1010)₂.


Develop a C program to read a matrix and find its saddle point. A saddle point is an element that is the minimum in its row and also the maximum in its column. If such an element exists, display its position and value.

C Program to Find the Saddle Point in a Matrix
A saddle point is an element in a matrix that is the minimum element in its row and maximum element in its column.

Program

c

#include <stdio.h>

int main()
{
    int a[10][10], m, n;
    int i, j, k;
    int min, max, found = 0;
    printf("Enter number of rows and columns: ");
    scanf("%d%d", &m, &n);
    printf("Enter matrix elements:\n");
    for (i = 0; i < m; i++)
    {
        for (j = 0; j < n; j++)
        {
            scanf("%d", &a[i][j]);
        }
    }
    for (i = 0; i < m; i++)
    {
        min = a[i][0];
        k = 0;

   for (j = 1; j < n; j++)
        {
            if (a[i][j] < min)
            {
                min = a[i][j];
                k = j;
            }
        }
        max = 1;
        for (j = 0; j < m; j++)
        {
            if (a[j][k] > min)
            {
                max = 0;
                break;
            }
        }
        if (max == 1)
        {
            printf("\nSaddle point found!");
            printf("\nValue = %d", min);
            printf("\nPosition = (%d, %d)", i + 1, k + 1);
            found = 1;
        }
    }
    if (found == 0)
    {
        printf("\nNo saddle point exists.");
    }

  return 0;
}
Sample Output

text
Enter number of rows and columns: 3 3

Enter matrix elements:
1 2 3
4 5 6
7 8 9

Saddle point found!
Value = 7
Position = (3, 1)
Explanation
Read the number of rows and columns.

Read all the matrix elements.

Find the minimum element in each row.

Check whether that element is the maximum in its column.

If both conditions are satisfied, display its value and position.

If no such element exists, display "No saddle point exists."

Result: Thus, the C program to find and display the saddle point of a given matrix is executed successfully.


Log in for more personalized help with writing, rewriting, and translation.

Continue with Google

Log in
Formulate a C program to reverse a string entered by the user and display the reversed string

C Program to Reverse a String
Program

c

#include <stdio.h>
#include <string.h>

int main()
{
    char str[100], temp;
    int i, j;

    printf("Enter a string: ");
    gets(str);

    i = 0;
    j = strlen(str) - 1;

    while (i < j)
    {
        temp = str[i];
        str[i] = str[j];
        str[j] = temp;

        i++;
        j--;
    }

    printf("Reversed string = %s", str);

    return 0;
}
Sample Output

text
Enter a string: HELLO
Reversed string = OLLEH
Explanation
Read a string from the user.

Find the length of the string using strlen().

Initialize i to the first character and j to the last character.

Swap the characters at positions i and j.

Increment i and decrement j.

Repeat until i becomes greater than or equal to j.

Display the reversed string.

Result: Thus, the C program to reverse a string entered by the user is executed successfully.

Note: gets() is unsafe and removed from modern C. Use fgets(str, sizeof(str), stdin) instead for safer input.


Formulate a C program to count the frequency of each character in a given string and display the count of every character.

C Program to Count the Frequency of Each Character in a String
Program
#include <stdio.h>
#include <string.h>

int main()
{
    char str[100];
    int i, j, count;
    int visited[100] = {0};
    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);
    for (i = 0; str[i] != '\0'; i++)
    {
        if (str[i] == '\n' || visited[i])
            continue;
         count = 1;
       for (j = i + 1; str[j] != '\0'; j++)
        {
            if (str[i] == str[j])
            {
                count++;
                visited[j] = 1;
            }
        }
     printf("%c = %d\n", str[i], count);
    }

return 0;
}
# Output:
Enter a string: programming

p = 1
r = 2
o = 1
g = 2
a = 1
m = 2
i = 1
n = 1
# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.


# 19AI304-Fundamentals-of-C-Programming-2025-Odd-M3
# IAPR-3- Module 3 - FoC
# Ex.No:15
  Formulate a C program to remove duplicate words from a given string and display the string with only unique words.
# Date : 05/10/2026
# Aim:
  To formulate a C program to remove duplicate words from a given string and display the string with only unique words.
# Algorithm:
### Step 1:
  Start
### Step 2: 
  Include the standard input-output library: #include<stdio.h>.
### Step 3: 
  Declare a character array `str` to store the input string and a 2D array `words` to store individual words.
### Step 4: 
  Read the input string using `scanf("%[^\n]s", str);`
### Step 5: 
 Split the string into words:
 - Traverse the string character by character.  
 - When a space is encountered, terminate the current word with `'\0'` and move to the next row in `words`.  
 - Otherwise, copy the character into the current word.
### Step 6: 
  Compare each word with all other words to detect duplicates:
  - If a duplicate is found, mark it by setting the first character to `'\0'`.
### Step 7: 
  Print all words that are not marked as duplicates.
### Step 8: 
  Stop
# Program:
#include <stdio.h>
#include <string.h>

int main()
{
    char str[200], words[50][50];
    char result[200] = "";
    int i, j, k = 0, n = 0, found;
    printf("Enter a string: ");
    fgets(str, sizeof(str), stdin);
    char *token = strtok(str, " \n");
    while (token != NULL)
    {
        found = 0;
    for (i = 0; i < n; i++)
        {
            if (strcmp(words[i], token) == 0)
            {
                found = 1;
                break;
            }
        }
        if (found == 0)
        {
            strcpy(words[n], token);
            n++;
        }
        token = strtok(NULL, " \n");
    }
    for (i = 0; i < n; i++)
    {
        strcat(result, words[i]);
      if (i < n - 1)
            strcat(result, " ");
    }
    printf("String after removing duplicates:\n%s", result);
    return 0;
}

# Output:
Enter a string:
C is easy and C is interesting

String after removing duplicates:
C is easy and interesting
# Result: 
Thus, the program was implemented and executed successfully, and the required output was obtained.

