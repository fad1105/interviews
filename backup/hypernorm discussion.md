
2 d int 
sr and sc 
new color 


dfs( sr , sc , older value , new value )

for ( direction)
			update
		dfs( new direction)


```cpp

```


Text2Sql

django.models()

< 200
data 
- extract
- detailed_table.jsonl
- meta
- graph_



table
join 
genarate
valide 
run
visulate


rewrite_cte_llm() : rewriteen quesion , cte
llm(meta,cte,re) : choose table 
join
generate(joins, quesy, cte, detailed_tables)
validate
run
vaisulaze 


audio and video 


dostt : 


RAG : 

pdf 


- data ingestion
	- traslate 
	- chunking stagrgy 


- map reduce 
	- token


- k mean 
- token >> 


deepeval 


7 paprameter 


```

/*
An image is represented by a 2-D list of integers, where each integer
represents the colour of a pixel.

You are given:
    1. image    -> A 2-D list representing the image
    2. sr       -> Row index of the starting pixel
    3. sc       -> Column index of the starting pixel
    4. newColor -> The new colour to apply

Starting from image[sr][sc], replace the colour of:

    - The starting pixel
    - Every pixel that has the same original colour as the starting pixel
    - Every such pixel that is connected to the starting pixel
      through up, down, left, or right movement

Diagonal pixels are not considered connected.

Example:

Input:
image = [
    [1, 1, 1],
    [1, 1, 0],
    [1, 0, 1]
]
sr = 1
sc = 1
newColor = 2

Output:
[
    [2, 2, 2],
    [2, 2, 0],
    [2, 0, 1]
]

Starting position:

image[1][1] = 1

All pixels containing 1 that are connected to position (1, 1)
in four directions will be changed to 2.

The pixel at position (2, 2) remains 1 because it is only diagonally
connected to the starting region. Diagonal movement is not allowed.

Constraints / Assumptions:

- The image contains at least one row and one column.
- sr and sc are valid indices.
- Movement is allowed only in four directions:

      Up:    (row - 1, column)
      Down:  (row + 1, column)
      Left:  (row, column - 1)
      Right: (row, column + 1)

*/








/*
image = [
    [1, 2, 1],
    [1, 2, 0],
    [1, 0, 1]
]

(1,1) -
    (2 ,1) return
    (0,1 )
        (-1 , 1) return
        ( 1 , 1) return
        ( 0 , 2 ) 
            
        ( 0 , 0) 
*/
```