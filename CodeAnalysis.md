# Chess Project - Code Analysis


## Purpose of This Document
I am writing this as my own understanding of the chess project after reading through the source code. I am still learning OOP, so I am not trying to describe the code using complicated terms to sound technical. My aim is to explain what the program is doing, where OOP appears in it, how the chess rules are implemented, and how the computer player chooses a move.

The project is a C++ chess game with a graphical interface made using raylib. It supports Player vs Player and games against a bot. The main parts of the project are:

- main.cpp
- Board.cpp / Board.h
- RuleChecker.cpp / RuleChecker.h
- Engine.cpp / Engine.h
- Evaluator.cpp / Evaluator.h

The source code itself shows this separation clearly. main.cpp includes Board, Engine, Evaluator and RuleChecker, so the project is divided into different responsibilities rather than putting the whole game into one file.

## 1. First Impression Of The Project

The easiest way I understand the project is as five layers:

## 1. Board

   Stores the current state of the chess game.

## 2. Rulechecker

   Decides whether a chess move follows the rules and checks whether a king is under attack.

## 3. Engine

   Generates possible moves and searches for a good move for the bot using minimax.

## 4. Evaluator

   Gives a numerical score to a chess position so that the engine can compare positions.

## 5. Main.Cpp And Board Drawing/Input Code

   Handles the game loop, menu, mouse input, drawing, promotion and interaction with the player.

So the overall flow is roughly:

Player clicks
    |
    v
Board::move()
    |
    v
Create a temporary Board
    |
    v
RuleChecker checks the proposed move
    |
    v
If legal, update the actual Board
    |
    v
Switch turn
    |
    v
Checkmate / stalemate / promotion

For the bot:

Current Board
    |
    v
Engine generates possible Boards
    |
    v
Minimax searches several moves ahead
    |
    v
Evaluator scores the resulting positions
    |
    v
Best Board is returned
    |
    v
Game continues

## 2. Where Oop Is Used

The most obvious OOP part is the Board class.

In Board.h, the program defines:

class Board
{
public:
    Board();
    void initl();

    char squares[8][8];
    bool whiteturn = true;
    ...
};

The Board class represents one chess position.

This is an important OOP idea: instead of passing around a separate 8x8 array, turn variable, promotion variables and castling information everywhere, they are grouped into one object called Board.

For example:

Board board;

creates one object representing the current chess game state.

The constructor:

Board::Board()
{
    initl();
}

automatically initializes the board when the Board object is created.

This is the part I would describe as the strongest OOP feature in the project.

However, the project is not a fully object-oriented chess implementation. It uses a mixture of OOP and procedural programming.

Most of the chess logic is written as normal functions:

isValidMove()
isKingInCheck()
isCheckmate()
isStalemate()
generateMoves()
minimax()
evaluate()

These functions operate on Board objects rather than being member functions of Board.

So I would describe the design as:

"An OOP-based data model combined with procedural functions for game logic."


## 3. The Board Class

The Board class is basically the data structure representing a chess position.

The most important member is:

char squares[8][8];

This is the chessboard.

Each square contains a character representing a piece.

Uppercase means White:

P = White Pawn
R = White Rook
N = White Knight
B = White Bishop
Q = White Queen
K = White King

Lowercase means Black:

p = Black Pawn
r = Black Rook
n = Black Knight
b = Black Bishop
q = Black Queen
k = Black King

A space character means the square is empty.

The starting position is initialized in Board::initl():

r n b q k b n r

p p p p p p p p

- - - - - - - -

- - - - - - - -

- - - - - - - -

- - - - - - - -

P P P P P P P P

R N B Q K B N R

This is a simple representation and makes the chess logic easier because the program can identify the type and color of a piece from one character.

## 4. Why Board Is An Object

If I think about it in normal programming terms, a chess position has several pieces of information that belong together:

- Position of all pieces
- Whose turn it is
- En passant information
- Whether kings have moved
- Whether rooks have moved
- Promotion state
- Promotion square

Instead of having all these as unrelated variables, the program stores them inside Board.

For example:

bool whiteturn;
int enPassantCol;
int enPassantRow;
bool whiteKingMoved;
bool blackKingMoved;
bool whiteRookAMoved;
bool whiteRookHMoved;
bool blackRookAMoved;
bool blackRookHMoved;
bool isPromoting;
int promotionRow;
int promotionCol;

This is an example of grouping related data into a class.

The engine also benefits from this design because a complete chess position can be copied simply:

Board candidate = board;

That becomes very useful for searching possible moves.

## 5. Encapsulation Is Weak

Although Board is a class, almost all of its data is public.

For example:

char squares[8][8];
bool whiteturn;
bool isPromoting;

are directly accessible from outside the class.

That means code such as:

board.squares[row][col] = 'Q';

is allowed.

In a stronger OOP design, these variables would normally be private, and controlled functions would be used to change them.

For example, conceptually:

board.movePiece(...);
board.setPromotion(...);
board.changeTurn();

This would give the Board class more control over its own state.

So, I would say that the project uses the class concept, but it does not make full use of encapsulation.



## 6. Inheritance And Polymorphism


There is no structure such as:

class Piece
class Pawn : public Piece
class Knight : public Piece
class Queen : public Piece

Instead, all pieces are represented by characters inside the Board array.

There is also no obvious runtime polymorphism using virtual functions.

For example, the program does not call:

piece->move();

and allow Pawn, Knight, Bishop etc. to provide their own implementation.

Instead, RuleChecker.cpp uses conditions such as:

if(piece == 'P')
if(piece == 'N')
if(piece == 'B')
if(piece == 'Q')

So piece behavior is selected using character comparisons rather than inheritance and polymorphism.


## 7. How The Chessboard Is Drawn

raylib is responsible for the graphical part.

The board is an 8 x 8 grid.

The code defines:

BOARD_SIZE = 80 * 8
SQUARE_SIZE = BOARD_SIZE / 8

So each square is 80 pixels.

For every row and column, the program draws a rectangle.

The color is selected using:

(row + col) % 2

This creates the alternating light and dark chessboard pattern.

Then the character in squares[row][col] is checked using a switch statement.

For example:

case 'P':
    DrawPiece(white_pawn_texture, ...);

case 'k':
    DrawPiece(black_king_texture, ...);

So there is a separation between:

- Internal representation: characters
- Visual representation: textures/images

The program does not store images inside the chess logic. It stores a simple character and converts that character to a texture only when drawing.

## 8. How A Human Move Works

The human player interacts through the mouse.

The move() function first checks whether the left mouse button was pressed.

Then the mouse position is converted into a row and column:

col = (mouse.x - BOARD_OFFSET_X) / SQUARE_SIZE;
row = (mouse.y - BOARD_OFFSET_Y) / SQUARE_SIZE;

This converts screen coordinates into chessboard coordinates.

For example, if the mouse is clicked on the fourth column, the program can determine which chess square was selected.

There are basically two clicks.

First click:
Select a piece.

Second click:
Select its destination.

The program remembers the selected square using:

selectedRow
selectedCol
pieceSelected

These variables are global in Board.cpp.

## 9. The Temporary Board Idea

One of the most important ideas in the code is the temporary Board.

When the player tries to move, the program does:

Board temp = b;

This makes a copy of the current position.

Then it applies the proposed move to temp:

temp.squares[row][col] = temp.squares[selectedRow][selectedCol];
temp.squares[selectedRow][selectedCol] = ' ';

The original board has not changed yet.

Then:

if(isValidMove(b, temp))
{
    b = temp;
}

This is a very good general programming idea.

Instead of changing the real game and then trying to undo the move if it is illegal, the program first creates a possible future state.

If the future state is legal, it becomes the real state.

This same idea is extremely important for the chess engine.

## 10. How Isvalidmove() Works

isValidMove(oldBoard, newBoard) compares two Board objects.

The old board is the current position.

The new board is the position after the proposed move.

First, it tries to find where the moving piece came from.

Then it finds where that piece went.

Once it knows:

fromRow
fromCol
toRow
toCol
movingPiece
targetPiece

it checks the movement rules based on the piece.

For example, a white pawn normally moves:

toRow = fromRow - 1

and it can capture diagonally.

A black pawn moves in the opposite direction.

A knight checks for the L-shaped movement:

2 rows and 1 column
OR
1 row and 2 columns

A bishop checks whether:

abs(toRow - fromRow) == abs(toCol - fromCol)

That means the movement is diagonal.

A rook checks whether the movement is in the same row or column.

A queen combines rook-like and bishop-like movement.

A king can move one square in any direction.

## 11. Why Path Checking Is Needed

For pieces such as rook, bishop and queen, it is not enough to check the starting and ending squares.

The pieces cannot jump over another piece.

That is why the project has:

isPathClearStraight()

and

isPathClearDiagonal()

For example, if a rook wants to move from:

a1 to a5

the program checks:

a2
a3
a4

If any of those squares contains a piece, the move is rejected.

This is how the program represents the "pieces cannot jump over each other" rule.

## 12. Capturing

Capturing is handled by looking at targetPiece.

For example, for a white bishop:

targetPiece == ' ' || isBlackPiece(targetPiece)

means the bishop can move if the destination is empty or contains a black piece.

A white piece cannot capture another white piece.

The same logic is reversed for black pieces.

The actual capture is therefore very simple in this representation.

The destination square is replaced with the moving piece, so the old piece on that square disappears.

## 13. Checking The King

The function:

isKingInCheck()

is one of the most important functions.

It first searches the board for the king.

If we are checking the white king, it searches for:

'K'

If checking the black king, it searches for:

'k'

After finding the king, it examines enemy pieces and asks whether any of them can attack the king.

For pawns, it checks diagonal attacks.

For knights, it checks the L-shaped attack.

For bishops, it checks diagonal attacks and whether the path is clear.

For rooks, it checks straight attacks and whether the path is clear.

For queens, it checks both straight and diagonal attacks.

For kings, it checks adjacent squares.

So the function is basically asking:

"Can any opponent piece legally attack the king's current square?"

## 14. Checkmate

The program defines checkmate as:

The king is currently in check
AND
there is no legal move available.

The function isCheckmate() is:

return isKingInCheck(board, whiteToMove)
       && !hasAnyLegalMove(board, whiteToMove);

This is a very clean way to express the chess definition.

hasAnyLegalMove() tries possible moves and checks whether at least one is legal.

If the king is in check and no legal move exists, it is checkmate.

## 15. Stalemate

Stalemate is similar but with one important difference.

The king is NOT in check.

But the player has no legal move.

The code expresses this as:

return !isKingInCheck(board, whiteToMove)
       && !hasAnyLegalMove(board, whiteToMove);

So:

Check + no legal move = Checkmate

No check + no legal move = Stalemate

This is a good example of how a chess rule can be translated directly into a boolean expression.

## 16. Castling

Castling is treated specially because two pieces move at the same time.

Normally, the program assumes one piece moves from one square to another.

For castling, the king moves two squares and the rook also moves.

For example, white kingside castling:

King: e1 -> g1
Rook: h1 -> f1

The code detects that the king moved two columns:

abs(col - selectedCol) == 2

Then it moves the rook as well.

The RuleChecker also checks conditions such as:

- The king has not moved
- The rook has not moved
- The squares between them are empty
- The king is not currently in check
- The king does not pass through an attacked square

This shows that special chess rules need additional state beyond just the board array.

## 17. Pawn Promotion

Promotion is handled separately because the player has to choose the new piece.

If a white pawn reaches row 0:

b.isPromoting = true;

If a black pawn reaches row 7:

b.isPromoting = true;

The game then displays a promotion dialog.

The player can choose:

Queen
Rook
Bishop
Knight

The selected character is written into the promotion square.

For example, choosing a white queen produces:

'Q'

After promotion, the turn is changed.

This is another example where the Board object stores temporary game state.

## 18. The Chess Engine

The bot is implemented in Engine.cpp.

The important functions are:

generateMoves()
minimax()
engineMove()

The basic idea is:

## 1. Generate All Possible Moves.

## 2. Look Ahead Several Moves.

## 3. Evaluate The Resulting Positions.

## 4. Choose The Move With The Best Score.


## 19. Generatemoves()

generateMoves() goes through all 64 squares.

For every piece belonging to the player whose turn it is, it tries moving that piece to every other square.

This sounds inefficient, but the rule checker filters the possibilities.

The general process is:

for every piece
    try every destination
        create a Board copy
        apply the move
        ask isValidMove()
        if legal, save the resulting Board

The important thing here is that the engine stores complete Board objects as possible future positions.

For example:

std::vector<Board> moves;

means a list of possible chess positions.

This is another place where the Board class is useful.

## 20. Minimax

The bot uses the minimax algorithm.

I understand minimax as assuming that both players are trying to get the best result for themselves.

If it is White's turn, White tries to maximize the evaluation score.

If it is Black's turn, Black tries to minimize the evaluation score.

The code reflects this directly.

For White:

best = maximum score

For Black:

best = minimum score

The function calls itself recursively:

minimax(next, depth - 1, false)

or

minimax(next, depth - 1, true)

So the algorithm creates a tree of possible moves.

A simplified example:

Current position
|
+-- White move A
|   |
|   +-- Black response 1
|   +-- Black response 2
|
+-- White move B
    |
    +-- Black response 1
    +-- Black response 2

The engine looks deeper into these possibilities and chooses the move that gives the best result assuming the opponent also plays well.

## 21. Why Depth Matters

The engine uses:

const int DEPTH = 4;

In engineMove(), the first move is selected and minimax searches further positions with reduced depth.

A larger depth generally means the engine can think further ahead, but it also means more positions need to be examined.

This creates a tradeoff:

Higher depth:
- Better potential decisions
- Much more computation

Lower depth:
- Faster
- Less accurate

For a simple desktop chess project, depth 4 is a practical compromise.

## 22. The Evaluator

Minimax needs a way to decide whether one chess position is better than another.

That is the job of evaluate().

The evaluator gives the board a numerical score.

The code uses piece values such as:

Pawn
Knight
Bishop
Rook
Queen
King

The exact values are different for middlegame and endgame.

For example, the queen has a much larger value than a pawn.

The evaluator also has position tables.

These are called piece-square tables.

They give bonuses or penalties depending on where a piece is located.

So the engine does not only ask:

"Who has more pieces?"

It also asks something closer to:

"Are the pieces placed on useful squares?"

## 23. Middlegame And Endgame Evaluation

The evaluator has two sets of values:

Mg = middlegame
Eg = endgame

The program calculates:

mgScore
egScore
phase

and combines them.

The reason is that good chess positions can change depending on the stage of the game.

For example, king activity is usually more dangerous in the middlegame but becomes more useful in the endgame.

The code therefore blends the middlegame and endgame scores according to the current phase.

This is a more advanced part of the project compared with simply assigning fixed piece values.

## 24. How The Bot Actually Makes A Move

The complete bot process can be summarized as:

engineMove(board)

## 1. Determine Whose Turn It Is.

## 2. Generate All Legal Moves.

## 3. If There Are No Moves, Return The Current Board.

## 4. Take Each Possible Move.

## 5. Run Minimax On That Position.

## 6. Get A Numerical Score.

## 7. Compare The Scores.

## 8. Select The Best Move.

## 9. Return The Selected Board.

Then main.cpp does:

Board newBoard = engineMove(board);

and replaces the current board.

So the bot does not directly manipulate the graphical pieces.

It works with Board states.

The graphical code later draws whatever state the Board contains.

## 25. Separation Of Responsibilities

One thing I liked in the project is that different parts of the program have different jobs.

main.cpp:
- Starts the window
- Shows the menu
- Controls the game loop
- Decides whether the human or bot should move
- Handles promotion display
- Checks end-game conditions

Board.cpp:
- Initializes the board
- Draws the board
- Handles mouse movement
- Handles selecting and moving pieces

RuleChecker.cpp:
- Checks piece movement
- Checks paths
- Checks attacks on the king
- Validates the final position

Engine.cpp:
- Generates possible moves
- Runs minimax
- Chooses the bot move

Evaluator.cpp:
- Gives positions a score

This separation makes the code easier to understand than putting everything into main.cpp.


Coming from C, the biggest difference I notice is the use of a class to represent a chess position.

In C, I might create a struct containing the board and other information, then pass that structure to many functions.

C++ allows the same idea to be represented as a class.

Here:

Board

is the object representing the state of a chess game.

The functions still exist separately, but they accept Board objects.

The project therefore helped me understand that OOP is not simply "using classes".

The main OOP ideas are about deciding what should be represented as an object, what data belongs together, and what behavior should belong to that object.

In this project, the Board is the main object, but the design could go further toward OOP.




## 27. Some Things I Noticed in The Code

This section is based on reading the provided source rather than assuming that the project is perfect.

## 1. The Board Class Exposes Most Of Its Data Publicly.

This makes the code easier to write, but weaker in terms of encapsulation.

## 2. The Piece Objects Do Not Actually Exist.

Pieces are represented by characters.

## 3. Inheritance And Virtual Functions Are Not Used.

## 4. A Lot Of Logic Is Handled By Free Functions.

## 5. The Same Board Object Is Copied Many Times.

This is useful for minimax because every possible move can be represented as a separate board state.

## 6. The Engine Automatically Promotes A Pawn To A Queen In Generatemoves().

The human interface instead gives the player a choice of promotion piece.

## 7. The Program Uses A Depth-Limited Minimax Rather Than Searching Until The End Of The Game.

## 8. The Evaluator Is Considerably More Advanced Than A Simple Material-Count Evaluator Because It Uses Piece-Square Tables And Game Phase.

