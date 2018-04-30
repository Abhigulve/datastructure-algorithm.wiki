
***
Bit Manupulation Notes:-


Calculate Number of 1's in binary representation of number :-
   
Algorithm :-

    int count_one (int n)
    {
        while( n )
        {
         n = n&(n-1);
         count++;
         }
         return count;
    }

Let's have example :-

n = 14 (1110)

n-1 = 13 (1101)

n=n&(n-1) =(1110)&(1101) =1100 

now n= 12 (1100)

n= (12 & 11) =(1100)& (1011) =1000

n=8

n=(8&7) (1000 & 0111) =(0000)

with 3 iterations we are done 

complexity is o(k) i.e. k is number of ones in binary

### Get The right most set Bit:- 

  X^ ( x &( x-1 ))

   x = 10 = (1010)2 x & (x-1) = (1010)2 & (1001)2 = (1000)2

   x ^ (x & (x-1)) = (1010)2 ^ (1000)2 = (0010)2

