# Print All Duplicate Characters in a String

This repository contains my Java solution for the **Print All the Duplicates in the Input String** problem from GeeksforGeeks.

## Problem Link
https://www.geeksforgeeks.org/dsa/print-all-the-duplicates-in-the-input-string/

---

## Problem Statement

Given a string, print all duplicate characters along with their frequencies.

---

## My Approach

In this solution:

- Used a `LinkedHashMap` to store character frequencies
- Traversed the string character by character
- Counted occurrences using `getOrDefault()`
- Printed only characters whose frequency is greater than 1
- Used `LinkedHashMap` to maintain insertion order

---

## Java Solution

```java
import java.util.*;

public class removedup {

    public static void main(String[] args) {

        String str = "geeksforgeeks";

        LinkedHashMap<Character,Integer> map = new LinkedHashMap<>();

        for(int i = 0; i < str.length(); i++) {

            char x = str.charAt(i);

            map.put(x, map.getOrDefault(x, 0) + 1);
        }

        for(char x : map.keySet()) {

            if(map.get(x) != 1) {

                System.out.println(x + " : " + map.get(x));
            }
        }
    }
}
Example

Input:

geeksforgeeks

Output:

g : 2
e : 4
k : 2
s : 2
Concepts Used
Strings
HashMap
LinkedHashMap
Frequency Counting
Character Traversal
Why LinkedHashMap?

LinkedHashMap preserves insertion order, so duplicate characters are printed in the same order they appear in the string.

Time Complexity
O(n)
Space Complexity
O(n)
Learning Outcome

Through this problem, I practiced:

Frequency counting using HashMap
Iterating through map elements
Using getOrDefault()
Understanding insertion order in LinkedHashMap

⭐ Consistently practicing DSA and uploading solutions to GitHub.
