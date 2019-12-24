Welcome to the Dynamic-Programming wiki!

1. Given a matrix. Find total paths to reach from 0,0 to m,n in matrix .

1   3   5   8
4   2   1   7
4   3   2   3

Minimum cost to travel from top left to bottom right 

1   4   9   17      1   3   5   8      
5   6   7   14      4   2   1   7
9   9   9   12      4   3   2   3

 1 -> 3 -> 2 -> 1 -> 2 ->3 = 12

so the formula is 
T[i][j] = value [i][j] + min ([i-1][j],[i][j-1])

