# ♟️ Console-Based Chess Game Using C

A two-player console-based chess application developed using the C programming language as part of the Software Development Fundamentals-1 project at Jaypee Institute of Information Technology.

## 📌 About the Project

This project implements a playable chess game for two human players sharing the same computer. The chessboard is represented using an 8×8 two-dimensional character array, while individual functions handle piece movement, board management, input processing and game-state validation.

The project focuses on applying fundamental C programming concepts to develop an interactive, rule-based application.

## 🚀 Features

- Complete 8×8 chessboard representation.
- Movement validation for all six chess pieces.
- Turn-based gameplay for two players.
- Detection of check, checkmate and stalemate.
- Kingside castling.
- Pawn promotion to Queen, Rook, Bishop or Knight.
- Prevention of illegal moves that expose the king.
- Coordinate-based move input (e.g., `e2e4`).
- Option to replay or exit after a game.

## 🛠️ Technologies Used

- **Language:** C
- **Compiler:** GCC / MinGW (depending on the build environment)
- **IDE:** Visual Studio Code
- **Libraries:** stdio.h, stdlib.h, string.h, ctype.h

## ▶️ How to Run

1. Download or clone this repository.
2. Open the project folder.
3. Run `chess3.exe` on a compatible Windows system.

Alternatively, compile the source code using GCC:

```bash
gcc chess3.c -o chess3.exe
```

Then execute:

```bash
chess3.exe
```

## 📚 Concepts Demonstrated

- One-dimensional and two-dimensional arrays
- Structures and pointers
- Functions and modular programming
- Loops and conditional statements
- String handling and character manipulation
- Basic game logic and validation

## 🔮 Future Improvements

- Graphical user interface (GUI).
- Computer-controlled opponent using chess AI.
- Online multiplayer functionality.
- En passant and queenside castling.
- Move history and undo functionality.

## 👨‍💻 Project Information

**Institution:** Jaypee Institute of Information Technology  
**Department:** Computer Science and Engineering  
**Course:** Software Development Fundamentals-1  
**Academic Session:** 2026–2030

**Developed as a collaborative academic project.**

---

*This project demonstrates the practical implementation of C programming concepts through a console-based chess application.*
