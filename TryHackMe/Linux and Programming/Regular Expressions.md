#pc #theory 

# What regexp are?

Regular expressions or regex are patterns of text you define to search. They came when you are not only looking after a simple string, but a word that contains e.g special characters, or when the string ends with a specific letter, or a any words that end with numbers. That is where regular expressions comes in

# Charsets

A charset is defined by  enclosing in `[` and `]` the characters that you want to match. Then, it finds **every occurrence** of the pattern you have defined. For example the search after `[abc]` will match `a`, `b` and `c`. You can set `[abc]zz`, and it will match `azz`, `bzz`, and `czz`. You can also set **ranges** via `-`. For example, `[a-c]zz` is the same as the one above. With this, you can combine as well, like `[a-cx-z]zz` will give back `azz`, `bzz` etc... 

We can set alphabetical characters as well, if we set e.g. `[a-zA-Z]`, it will give us back every lowercase and uppercase letter. We can combine numbers with 
letters, e.g. `file[1-3]`, and it will give us back `file1`, `file2` and `file3`. 

We can exclude character from a charset with the `^` symbol, and include everything else. `[^k]ing` will match `ring` and `sing` but will not with `king`, or `[a-c]at` will exclude `bat` as well. 

**Note 1**: Don't confuse strings with charsets. The charset `[abc]` will match the string `abc`, but also `cba` and `ca`. It doesn't match the string, but rather **every occurrence** of the specified characters in that string.

**Note 2**: When specifying charsets, you should type the letters in the same order they appear in the questions, to avoid typing something correct that is not the right answer.

**Note 3: Answering some of these questions is going to be tricky.** Often times there are many different patterns that match specific strings. That means (as stated in the previous note) that you may find a proper solution that isn't the right answer for this room (because there can only be one). The right answer is typically the most efficient regex for that question. Efficient in this context means 2 things:  
    **1. Be specific.** Here's an example: you could match any character from a to c using the `[a-z]` charset. But if the question only requires you to match characters from `a` to `c`, you should use the `[a-c]` charset, not `[a-z]`.  
    **2. Don't be too specific.** In contrast to the previous example, if a question requires you to match `a`, `c`, `f`, `r`, `s`, `z`, at that point, the expression that matches those specific characters would get longer and more complicated. So, it would make more sense to use `[a-z]`, because it is short and simple.

# Wildcards and Optinal Characters

This used to define any single character (except the line break of course), via `.` dot. `a.c` will match `aaac` and `a!c` as well. You can also set an optimal character using the `?` question mark