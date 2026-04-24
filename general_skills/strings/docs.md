Chalenge: Strings It
Category: General Skills
Difficulty: Easy

Instruction:
Finding a flag between binary characters.

Solution:
Because the flag is in string, I use strings command to sort the string characters only then combine it with grep "picoCTF" so it becomes strings <file_name> | grep "picoCTF"

Lesson Learned:
Command strings ready the file byte by byte and only outputs the string type characters- skipping the rest.
