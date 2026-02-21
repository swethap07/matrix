# matrix
row sum and column sum of a matrix
#include <stdio.h>

int main()
{
    int a[5][5], i, j, r, c, sum;

    printf("Enter rows and columns: ");
    scanf("%d %d", &r, &c);

    printf("Enter matrix elements:\n");
    for(i = 0; i < r; i++)
        for(j = 0; j < c; j++)
            scanf("%d", &a[i][j]);

    // Row Sum
    for(i = 0; i < r; i++)
    {
        sum = 0;
        for(j = 0; j < c; j++)
            sum = sum + a[i][j];

        printf("Row %d Sum = %d\n", i+1, sum);
    }

    // Column Sum
    for(j = 0; j < c; j++)
    {
        sum = 0;
        for(i = 0; i < r; i++)
            sum = sum + a[i][j];

        printf("Column %d Sum = %d\n", j+1, sum);
    }

    return 0;
}
