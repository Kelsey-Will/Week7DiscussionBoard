#include <iostream>
using namespace std;

int main() {
    // Declare a 2D array with 2 rows and 3 columns
    int matrix[2][3] = {
        {1, 2, 3},
        {4, 5, 6}
    };

    // Error 1: Incorrect index access (out-of-bounds row)
    cout << "Value at matrix[2][1]: " << matrix[2][1] << endl;

    // Error 2: Misuse of assignment (trying to assign to an output stream)
    cout << "Sum: " << cout = matrix[0][0] + matrix[0][1] << endl;

    return 0;
}
