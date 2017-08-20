# Introduction

# Types
## InternalMove
## Field
## Rank
`
struct Rank
{
	Type type;
	bool isWhite;
	bool const operator!=(const Rank& right);
};
`
## Thrown exceptions
1. INVALID_MOVE - Base exception thrown if move is not valid formally. ex. Rook moving diagnoaly
1. WRONG_COLLOR:INVALID_MOVE- Thrown whenever a wrong color piece is being moved. ex. Black pawn moved during white's turn.
1. THREEFOLD_REPETITION:INVALID_MOVE - Thrown whenever a specific board state have repeated three times and thus the game has ended in a stalemate
1. MOVE_BLOCED:INVALID_MOVE - thrown whenever a piece is being moved over another piece (when applicable) or target field is blocked
1. KING_IN_DANGER:INVALID_MOVE - Thrown whenever a player ends a move with a check on their king.