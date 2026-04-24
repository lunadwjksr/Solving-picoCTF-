Chalenge: Big Zip
Category: General Skills
Difficulty: Easy

Instruction:
Finding a flag within .zip folder with many subfolders and subfiles.

Solution:
Used unzip big-zip-files.zip in the terminal to unzip the given folder then use grep -r "picoCTF" big-zip-files to find the flag.

Lesson Learned:
Using grep without -r (recursive) followed by folder name wouldn't work because it's only for searching a certain word inside a file. Recursive- if followed by a folder name- is used to search through all subfiles and subfolders inside it.