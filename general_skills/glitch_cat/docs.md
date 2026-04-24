Chalenge: Glitch Cat
Category: General Skills
Difficulty: Easy

Instruction:
Access the remote server with nc <remote_server> <port> which leads to an encrypted flag.

Solution:
I copied the netcat to the remote server and it gives me an encrypted flag. By the hints, it's called ASCII (American Standard Code for Information Interchange) encodings and it's a valid python characters. So, I ran python terimnal by typing "python" in the terminal and print the encrypted flag with the syntax print(<encoded_flag>). As expected, it returns the full characters of the flag. Then, I typed exit to exit from python.

Lesson Learned:
I learned that ASCII is a 7-bit character encoder with a total of 128 characters. I also learned about the difference between nc and ssh where ssh is more secure because it asked for a password while nc can be freely accessed.

