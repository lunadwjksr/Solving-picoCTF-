Chalenge: Tab, Tab, Attack
Category: General Skills
Difficulty: Easy

Instruction:
A .zip file was given with a single subfolder that has a subfolder with a subfolder inside it. There were about 5 nested subfolder and stopped on one with 2 files inside.

Solution:
I unzip the folder in the terminal, then go into the download folder to start my search. I open the unzipped folder starting with the first letter of it, and clicked on Tab to let it finish on its own so I don't have to type for too long. It opens up another folder. I noticed by using ls that there's only 1 folder inside the first folder. So, I Tab-ed my way to the last folder because it turns out that each of those folder only contains one folder. Then, I faced two files from the last folder. One has format .c and one is juat a file without a format. I opened up the one with .c extension and it gives me the flag.

Lesson Learned:
I noticed that I can use grep "picoCTF" <first_folder_name> to make it easier to find the flag but I guess the objective of this challange is to get used to use Tab.