# LeetCode 2452 – Words Within Two Edits of Dictionary

## 📌 Problem Overview

You are given two string arrays: `queries` and `dictionary`.

For each word in `queries`, determine whether it can be transformed into any word in `dictionary` by modifying **at most two characters**.

Return a list of all such valid query words.

---

## 💡 Approach

### Key Idea:
Instead of computing full edit distance, we only care about **character mismatches at the same positions**.

### Steps:
1. For each `query` word:
   - Compare it with every word in `dictionary`.
2. Count the number of differing characters.
3. If the differences are **≤ 2**, it's a valid match.
4. Add the query word to the result.

---

## 🚀 Optimization Insight

- No need for dynamic programming (like Levenshtein distance)
- Since all words are of equal length, a **simple linear scan** works
- Early exit when mismatches exceed 2 → saves time

---

## ⏱️ Complexity

- **Time Complexity:**  
  `O(Q × D × L)`  
  Where:
  - Q = number of queries  
  - D = number of dictionary words  
  - L = length of each word  

- **Space Complexity:**  
  `O(1)` (excluding output list)

---

## 💻 Java Implementation

```java
class Solution {
    private boolean hasMatch(String query, String[] dictionary){
        boolean found = false;

        for(String dict : dictionary){
            int edits = 2;

            for(int i = 0; i < query.length(); i++){
                if(query.charAt(i) != dict.charAt(i)) edits--;
                if(edits < 0) break;
            }

            if(edits >= 0) found = true;
        }

        return found;
    }

    public List<String> twoEditWords(String[] queries, String[] dictionary) {
        List<String> result = new ArrayList<>();

        for(String query : queries) {
            if(hasMatch(query, dictionary)) result.add(query);
        }

        return result;
    }
}