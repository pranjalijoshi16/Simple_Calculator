# Simple_Calculator
Using c language 
#include <stdio.h>

int main() {
    float num1, num2, result;
    char operator;
    char choice;

    printf("===== SIMPLE CALCULATOR =====\n");

    do {
        printf("\nEnter first number: ");
        scanf("%f", &num1);

        printf("Enter an operator (+, -, *, /): ");
        scanf(" %c", &operator);

        printf("Enter second number: ");
        scanf("%f", &num2);

        switch(operator) {

            case '+':
                result = num1 + num2;
                printf("Result = %.2f\n", result);
                break;

            case '-':
                result = num1 - num2;
                printf("Result = %.2f\n", result);
                break;

            case '*':
                result = num1 * num2;
                printf("Result = %.2f\n", result);
                break;

            case '/':
                if(num2 != 0) {
                    result = num1 / num2;
                    printf("Result = %.2f\n", result);
                }
                else {
                    printf("Error! Division by zero is not allowed.\n");
                }
                break;

            default:
                printf("Invalid operator!\n");
        }

        printf("\nDo you want to calculate again? (yes/no): ");
        scanf(" %c", &choice);

    } while(choice == 'yes' || choice == 'Yes');

    printf("\nThank you for using the calculator!\n");

    return 0;
}
