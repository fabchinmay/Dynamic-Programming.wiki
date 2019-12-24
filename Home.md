Welcome to the Dynamic-Programming wiki!

1. Given a matrix. Find total paths to reach from 0,0 to m,n in matrix .


1   3   5   8

4   2   1   7

4   3   2   3


Minimum cost to travel from top left to bottom right 


1     4     9     17                 
            
5     6     7     14                 
     
9     9     9     12                 
    
 Shortest Traversal path is 

 1  ->  4  ->  6  ->  7  ->  9  ->  12
 The values for above matrix position is 

 1 (1) -> 3(4) -> 2(6) -> 1(7) -> 2(9) ->3 (12) = 12

so the formula is 
T[i][j] = value [i][j] + min ([i-1][j],[i][j-1])

