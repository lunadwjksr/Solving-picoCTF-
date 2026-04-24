Chalenge: Bases
Category: General Skills
Difficulty: Easy

Instruction:
Given a line of characters (seems to be encoded flag), find the flag.

Solution:
To encode, we can use base64 -d (decode). So, echo the characters like echo '<characters>' | base64 -d 

Lesson Learned:
Base64 is a binary text encoder using 64 printable characters. It translate the decoded characters into 6-bit. The -d stands for decode.
