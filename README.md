# Ex-4 Rail-Fence-Program

# IMPLEMENTATION OF RAIL FENCE – ROW & COLUMN TRANSFORMATION TECHNIQUE

# AIM:

# To write a C program to implement the rail fence transposition technique.

# DESCRIPTION:

In the rail fence cipher, the plain text is written downwards and diagonally on successive "rails" of an imaginary fence, then moving up when we reach the bottom rail. When we reach the top rail, the message is written downwards again until the whole plaintext is written out. The message is then read off in rows.

# ALGORITHM:

STEP-1: Read the Plain text.
STEP-2: Arrange the plain text in row columnar matrix format.
STEP-3: Now read the keyword depending on the number of columns of the plain text.
STEP-4: Arrange the characters of the keyword in sorted order and the corresponding columns of the plain text.
STEP-5: Read the characters row wise or column wise in the former order to get the cipher text.

# PROGRAM
***
#include <stdio.h> #include <string.h>

int main() { char text[100], key[100], temp; char matrix[20][20]; int len, rows, cols, i, j;

printf("Enter Plain Text: ");
scanf("%s", text);

printf("Enter Keyword: ");
scanf("%s", key);

len = strlen(text);
cols = strlen(key);
rows = (len + cols - 1) / cols;

// Arrange plaintext in matrix
for(i = 0; i < rows; i++)
{
    for(j = 0; j < cols; j++)
    {
        if(i * cols + j < len)
            matrix[i][j] = text[i * cols + j];
        else
            matrix[i][j] = 'X';
    }
}

// Sort keyword and corresponding columns
for(i = 0; i < cols - 1; i++)
{
    for(j = i + 1; j < cols; j++)
    {
        if(key[i] > key[j])
        {
            temp = key[i];
            key[i] = key[j];
            key[j] = temp;

            // Swap matrix columns
            for(int k = 0; k < rows; k++)
            {
                temp = matrix[k][i];
                matrix[k][i] = matrix[k][j];
                matrix[k][j] = temp;
            }
        }
    }
}

// Display cipher text column-wise
printf("\nCipher Text: ");
for(j = 0; j < cols; j++)
{
    for(i = 0; i < rows; i++)
    {
        printf("%c", matrix[i][j]);
    }
}

return 0;
}
***

# OUTPUT
<img width="1045" height="495" alt="Screenshot 2026-12-09 092009" src="https://github.com/user-attachments/assets/2590aa6a-af8c-43de-98b4-806a619c02c1" />
<img width="1046" height="502" alt="Screenshot 2026-12-09 092026" src="https://github.com/user-attachments/assets/8977f06d-53b1-4376-b658-f0962420d8c7" />
<img width="1043" height="502" alt="Screenshot 2026-12-09 092038" src="https://github.com/user-attachments/assets/0385a9f7-1cf5-4dc0-bf35-20dc6c61bea9" />


# RESULT
This program is executed successfully.
