#include <iostream>
using namespace std;

int main() {
    double firstNumber, secondNumber;
    char operation;

    cout << "Enter first number: ";
    cin >> firstNumber;

    cout << "Enter operation (+, -, *, /): ";
    cin >> operation;

    cout << "Enter second number: ";
    cin >> secondNumber;

    if (operation == '+') {
        cout << "Result: " << firstNumber + secondNumber;
    }
    else if (operation == '-') {
        cout << "Result: " << firstNumber - secondNumber;
    }
    else if (operation == '*') {
        cout << "Result: " << firstNumber * secondNumber;
    }
    else if (operation == '/') {
        if (secondNumber != 0) {
            cout << "Result: " << firstNumber / secondNumber;
        } else {
            cout << "Error: Cannot divide by zero!";
        }
    }
    else {
        cout << "Invalid operation!";
    }

    return 0;
}
