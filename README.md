#include <iostream>
#include <cctype>

using namespace std;

const int SIZE = 3;

// Function to print the 3x3 board to the console
void printBoard(char board[SIZE][SIZE]) {
    cout << "\n";
    for (int row = 0; row < SIZE; row++) {
        cout << " ";
        for (int col = 0; col < SIZE; col++) {
            cout << board[row][col];
            if (col < SIZE - 1) {
                cout << " | ";
            }
        }
        cout << "\n";
        if (row < SIZE - 1) {
            cout << "---+---+---\n";
        }
    }
    cout << "\n";
}

int main() {
    // Initialize the 2D array with cell numbers 1-9 so the user knows which cell to pick
    char board[SIZE][SIZE] = {
        {'1', '2', '3'},
        {'4', '5', '6'},
        {'7', '8', '9'}
    };

    int cell;
    char player;

    // 1. Print initial board
    printBoard(board);

    // 2. Ask the user which cell they want and whether they are X or O
    cout << "Enter the cell number (1-9) where you want to go: ";
    cin >> cell;

    while (cell < 1 || cell > 9) {
        cout << "Invalid cell. Please enter a number between 1 and 9: ";
        cin >> cell;
    }

    cout << "Do you want to place X or O? ";
    cin >> player;
    player = toupper(player);

    while (player != 'X' && player != 'O') {
        cout << "Invalid character. Please enter X or O: ";
        cin >> player;
        player = toupper(player);
    }

    // 3. Convert cell number (1-9) to 2D array row and column indices (0-2)
    int row = (cell - 1) / SIZE;
    int col = (cell - 1) % SIZE;
    board[row][col] = player;

    // 4. Print the updated board
    printBoard(board);

    return 0;
}
