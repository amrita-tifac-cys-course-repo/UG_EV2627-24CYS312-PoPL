# 24CYS312 - Principles of Programming Languages

## Lab 3 - Basic Functions in Haskell Programming
![](https://img.shields.io/badge/-07_Dec-orange)

```

numbers :: [Int]
numbers = [1, 2, 3, 4, 5, 96, 97, 98, 99, 100]
empty = []

main :: IO ()
main = do
    putStrLn "===== HASKELL LIST FUNCTIONS ====="

    putStrLn "\n1. head - First element"
    print (head numbers)

    putStrLn "\n2. tail - All except first"
    print (tail numbers)

    putStrLn "\n3. last - Last element"
    print (last numbers)

    putStrLn "\n4. init - All except last"
    print (init numbers)

    putStrLn "\n5. length - Number of elements"
    print (length numbers)

    putStrLn "\n6. null - Checks empty list"
    print (null numbers)
    print (null empty)

    putStrLn "\n7. reverse - Reverses list"
    print (reverse numbers)

    putStrLn "\n8. take - Takes first 3 elements"
    print (take 3 numbers)
    
    putStrLn "\n9. take - Takes first 6 elements"
    print (take 6 numbers)

    putStrLn "\n10. drop - Drops first 2 elements"
    print (drop 2 numbers)
    
    putStrLn "\n11. drop - Drops first 7 elements"
    print (drop 7 numbers)

    putStrLn "\n12. maximum - Largest element"
    print (maximum numbers)

    putStrLn "\n13. minimum - Smallest element"
    print (minimum numbers)

    putStrLn "\n14. sum - Sum of elements"
    print (sum numbers)

    putStrLn "\n15. product - Product of elements"
    print (product numbers)

    putStrLn "\n16. elem - Checks membership"
    print (3 `elem` numbers)
    print (13 `elem` numbers)

    putStrLn "\n17. notElem - Checks non-membership"
    print (8 `notElem` numbers)
    print (100 `notElem` numbers)

    putStrLn "\n16. replicate - Repeats an element"
    print (replicate 3 44)

    putStrLn "\n17. cycle - Repeats a list infinitely"
    print (take 10 (cycle [1, 2]))

    putStrLn "\n18. concat - Combines nested lists"
    print (concat [[1, 2], [3, 4], [44, 55]])

    putStrLn "\n19. zip - Combines two lists"
    print (zip [1, 2] ['a', 'b'])
    print (zip [1, 2] ['a', 'b', 'c'])

    putStrLn "\n20. unzip - Separates pairs"
    print (unzip [(1, 'a'), (2, 'b')])

    putStrLn "\n===== END OF PROGRAM ====="

```
