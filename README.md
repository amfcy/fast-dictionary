# Fast Dictionary

An English and Arabic dictionary that finds each word two ways, hashing and binary search, and shows how many comparisons each one took.

[![The live dictionary looking up the word water](preview.png)](https://amfcy.github.io/fast-dictionary/#try)

**[Open the slides](https://amfcy.github.io/fast-dictionary/)** · **[Try the dictionary](https://amfcy.github.io/fast-dictionary/#try)**

## What you can do

- Look up a word in either language and follow the path each algorithm took
- Add a word and search for it right away
- Run a test that checks every word in both directions
- Step through animated slides on hashing, merge sort and binary search
- Switch between Arabic and English, light and dark

## Results

Average comparisons per search, measured with the project's Python program:

| Words | Hashing | Binary search |
| ---: | ---: | ---: |
| 100 | 1.01 | 5.80 |
| 1,000 | 1.19 | 8.99 |
| 10,000 | 1.16 | 12.36 |
| 100,000 | 1.07 | 15.69 |

This repository holds the published page only. The Python program is not included.
