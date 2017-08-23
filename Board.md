# Introduction

# Types
## MoveType
`enum MoveTypes { Standard, EnPassan, PromotionQueen, PromotionTower, PromotionKnight, PromotionBishop, RochadeLeft, RochadeRight };`

`Standard` Represents most moves. This move type should be used for any moves, where other types are not aplicable

`EnPassan` Represents beating a pawn that moved two fields forward in the middle of its move, applicable only for pawns (for more infromation check [Wikipedia article](https://en.wikipedia.org/wiki/En_passant))

`PromotionQueen, PromotionTower, PromotionKnight, PromotionBishop` Represents promotions to different pieces. Aplicable only for pawns entering the final field by moving forwards **or by beating an other piece**

`RochadeLeft, RochadeRight` Represents rochades. Color of moved pieces is determined contextually by the Board.

## InternalMove
### Definition
`	struct InternalMove
	{
		InternalMove(Move toConvert);
		InternalMove();
		InternalMove(std::pair<short, short> from, std::pair<short, short> to, MoveTypes type);
		std::pair<short, short> from;
		std::pair<short, short> to;
		MoveTypes movetype;
		Move ConvertToExternal(bool amIWhite);
	};
`
### Methods
`InternalMove(Move toConvert);` A constructor that will generate IternalMove by converting Move defined in JudgeDredd.h. This effectively functions as "In" part of the IO interface of the project.

`InternalMove();` Generates a InternalMove with default values, to complete later. Using it in Board::ChangeState may lead to undefined behavior

`InternalMove(std::pair<short, short> from, std::pair<short, short> to, MoveTypes type)`

`Move ConvertToExternal(bool amIWhite);`

### Data
### How to construct a valid InternalMove
#### Moving a piece or beating
This is the simplest case. To move a piece
#### Rochades
#### En Passant
#### Promotions
## Field
### Definition
`	struct Field
	{
		Rank rank;
		int coveredByWhite = 0;
		int coveredByBlack = 0;
	};`

Struct Field contains primarily information on what rank is currently occupying it (more on rank in section Rank). Additionally it contains information on how many pieces can currently attack the given field, with a distinction between white and black pieces.
## Rank
### Definition
`
struct Rank
{
	Type type;
	bool isWhite;
	bool const operator!=(const Rank& right);
};
`

struct Rank contains type of piece, described in the next section, information whether the piece is white `bool isWhite;` and a `operator!=` allowing for comparison of two ranks.
`operator!=` will return `true` if and only if the compared pieces are of the same type and color, otherwise it will return `false`
### enum Type
`enum Type { Pawn = 2, Knight = 4, Bishop = 5, Tower = 10, Queen = 15, King = 1, Empty = 0 };`
This type contains all types of pieces on a chessboard, with their values assigned. It can be used in the evaluation function to calculate value of a board.
## Thrown exceptions
1. INVALID_MOVE - Base exception thrown if move is not valid formally. ex. Rook moving diagnoaly
1. WRONG_COLLOR:INVALID_MOVE- Thrown whenever a wrong color piece is being moved. ex. Black pawn moved during white's turn.
1. THREEFOLD_REPETITION:INVALID_MOVE - Thrown whenever a specific board state have repeated three times and thus the game has ended in a stalemate
1. MOVE_BLOCED:INVALID_MOVE - thrown whenever a piece is being moved over another piece (when applicable) or target field is blocked
1. KING_IN_DANGER:INVALID_MOVE - Thrown whenever a player ends a move with a check on their king.