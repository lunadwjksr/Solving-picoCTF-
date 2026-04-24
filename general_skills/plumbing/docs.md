Chalenge: Plumbing
Category: General Skills
Difficulty: Medium

Instruction:
Finding a flag in a streaming output.

Solution:
To connect to the server, I use nc because there is no password/authentication. To find the keyword "picoCTF", I use grep picoCTF. To combine them, I use pipe (|) so, it becomes nc <remote_server> | grep picoCTF

Lesson Learned:
All these times, I've used pipe just because I thought it's the syntax. But, now I know that it's to combine command. So, the output of before-pipe is the input to the after-pipe.