| Week No. | Task Type | Task | Description | Date Completed | Relevant Issue(s)/Branch(es)
| --- | --- | --- | --- | --- | ---
| 3 | Code | ~Implement Knuth-Morris-Pratt Algorithm~ | Use the string-matching function definition to implement the KMP Algorithm, which precomputes shift values using a prefix table, which is generated beforehand, and uses these to shift substrings forward when searching for matches in a superstring. | 9/8/23 | #1
| 3 | Docs | ~Update Code Documentation~ | Add comments to outstanding code, and to header files. | 9/12/23 | #2, #3
| 4 | Output | ~Add Debugging Output for Driver Program~ | Place flags and relevant conditional output for debugging in the main driver program. | 9/19/23 | #5
| 4 | Output | ~Add Debugging Output for KMP Algorithm Implementation~ | Place flags and relevant conditional output for debugging in the KMP Algorithm Implementation. | 9/19/23 | #5
| 4 | Code | ~Refactor Main Driver Functionality as "search" operation~ | By request, refactor the main functionality of the substring program into a unique operation, called "search", which will look for the first instance of a substring in a file of text, if one exists. | 9/19/23 | #5
| 4 | Code | ~Add "searchall" operation~ | Create a second operation, "searchall", which looks for all substring matches in the provided source file, if any exist. | 9/19/23 | #5
| 5 | Code | ~Adapt C strstr() to work with function definitions~ | Adapt the C Standard Library function strstr() and the algorithm it uses to search to work with the driver application, so it can be tested against the KMP Implementation. | 9/22/23 | TBA
| 5 | Testing | ~Add local test inputs to the repo~ | Update the gitignore and allow test text files to be pushed to the repo along with the source code | 9/22/23 | TBA
| 6 | N/A | N/A | Midterms Week, No activities planned | N/A | N/A
| 7 | Docs | ~Update Wiki~ | Update the wiki Laundry List with potential tasks that came up during Midterm Season. | 10/11/23 | N/A
| 7 | Build | ~Restructure Makefile + Repo~ | Organize the source code and headers into folders, to make the build and project more structured. | 10/11/23 | TBA
| 8 | Code | Create Alternate KMP that uses memchr() | Create an alternation of the KMP Implementation that uses memchr() from the C Standard Library. | TBA | TBA
| 8(?) | Research | Research more time-efficient String Searching Algorithms | Look and see if there are any more String Searching Algorithms that could be optimal for improving string search in PEXL | TBA | N/A
| 8(?) | Code | Implement Alternate KMP that doesn't use Heap Memory (?) | See if it is possible to alter the KMP Implementation to not use heap memory, and see if this can speed up the implementation. | TBA | TBA
| 8(?) | Code | Implement Alternate code that uses C Null-Terminated Strings (?) | Create alternate versions of the code that uses C-Style Null-terminated strings, and see if this can speed up current implementations. | TBA | TBA
| 8(?) | Code | Implement Rabin-Karp Algorithm | Use the string-matching function definition to implement the Rabin-Karp Algorithm, which uses hashing on sections of the superstring to assume when comparisons with the substring can start, that are the same byte-length as the substring. | TBA | TBA
| ? | Testing | Test Algorithm Speeds with Hyperfine | Fetch Hyperfine and use this utility to test the speeds of the candidate algorithms implemented. | TBA | TBA
| ? | Output | Add verbose output to support full match line display | Add code to allow verbose output to show the line of occurrence for each match found by search and searchall. | TBA | TBA
| ? | Testing | Write bash/shell tests for the driver application and algorithm code | Use shell scripting to write tests for algorithms implemented and for speed/performance comparisons. | TBA | TBA
| N/A | Code | Implement Boyer-Moore Algorithm (?) | TBA | N/A | TBA
