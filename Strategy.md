# Strategy

There are lots of ways to win.

## Efficiency

1. Parsing

Once you receive the String with the board data, you need to parse it.
You can use your favourite parser, but you'll want to go for the fastest parser out there.

2. Finding possible moves

Finding possible moves, requires you to implement an algorithm that can do that.
Again, the faster you can do this, the more time you have to look ahead.

3. Evaluation function

For each possible move, you need to evaluate the board. This can be as easy as counting the number of stones, but it can be very complex as well.

Simple evaluation function:

```
    private fun go() {
        val board = arrayOf(arrayOf(0, 0, 1),arrayOf(-1, -1, 1),arrayOf(0, 0, 1))
        val score = eval(board, 1)
    }

    private fun eval(board: Array<Array<Int>>, color: Int): Int {
        return color * board.sumBy { it.sumBy { it } }
    }

```