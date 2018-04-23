Bit Manupulation Notes:-


Calculate Number of 1's in binary representation of number :-
   Algorithm :-

`int count_one (int n)`

        `{`

            `while( n )`

            `{`

            `n = n&(n-1);`

               `count++;`

            `}`

            `return count;`

    `}

`