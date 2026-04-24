Chalenge: What's a Net Cat
Category: General Skills
Difficulty: Easy

Instruction:
Access the remote server with netcat (nc) given a port and the remote server.

Solution:
I used the commad nc <remote_server> <port> and got the flag immediately.

Lesson Learned:
On my first try, I add -p before typing the given port. Turns out, it won't get me to connect to the remote server. It turns out -p in shh and in nc are different. The -p (source_port) in nc reffered to the port of my laptop/local machine.