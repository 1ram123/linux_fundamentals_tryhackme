# linux_fundamentals_tryhackme
My practical learning journey through TryHackMe linux fundamentals part 1, including linux commands , file management, searching, and output redirection. 

## 1. Introduction

This repository documents my practical learning experience while completing the Linux Fundamentals Part 1 room on TryHackMe.
I used the TryHackMe virtual Linux machine to perform practical exercises and understand how Linux commands work.
## 2. Learning Objectives
During this challenge, I focused on:
- Understanding the Linux command-line environment.
- Navigating directories and exploring files.
- Reading file contents.
- Searching for information using Linux commands.
- Understanding input and output redirection.
- Practicing commands through a Linux terminal.
## 3. Commands and Concepts Practiced

### 3.1 'ls' – Listing Files and Directories

Purpose: Displays files and directories in the current location.
Example:
ls -l : To list detailed information

### 3.2 'cd' – Changing Directories
**Purpose:** Moves from one directory to another.
Example:
cd folder1 : to change directory to folder1
To return to the parent directory
cd .. : To list detailed information

### 3.3 'cat' – Reading File Contents
**Purpose:** Displays the contents of a file in the terminal.
Example:
cat notes.txt : This command is useful when we need to read text files without opening a separate text editor.

### 3.4 'grep' – Searching Text
**Purpose:** Searches for specific text or patterns inside files.
Example:
grep "THM" access.log : This searches the file `access.log` and displays lines containing the text `THM`.
Other useful examples:
grep -i "linux" notes.txt : Searches without distinguishing uppercase and lowercase letters.
grep -n "error" system.log : Displays matching lines together with their line numbers.

### 3.5 'echo' – Displaying Text
**Purpose:** Prints text to the terminal.
Example:
echo "Hello Linux"
Output:  Hello Linux

### 3.6 Output Redirection (`>`)
**Purpose:** Redirects command output into a file.
Example:
echo "TryHackMe" > thm : This creates a file named 'thm' containing the text `TryHackMe`.
If the file already exists, its previous contents are overwritten.

### 3.7 Append Redirection (`>>`)
**Purpose:** Adds new content to the end of an existing file without replacing its previous contents.
Example:
echo "Linux Fundamentals" >> thm

### 3.8 `find` – Finding Files and Directories
**Purpose:** Locates files and directories based on specified search criteria.
Example:
find . -name "*.txt" : This searches for files ending in `.txt` under the current directory.

## 4. Difference Between `find` and `grep`
These commands perform different searching operations.

find  Locates files and directories 
 grep Searches for text inside files 
For example, `find` can locate a file, while `grep` can search for a particular word inside that file.

## 5. Practical Exercises

The following examples demonstrate the Linux operations studied during this challenge.
**Exercise 1: List directory contents**
ls

**Exercise 2: Enter a directory**
cd folder1

**Exercise 3: Read a file**
cat filename

**Exercise 4: Search for text**
grep "THM" access.log

**Exercise 5: Create and append file content**
echo "I am learning Linux" > myfile
echo "I am learning cybersecurity" >> myfile
cat myfile
## 6. Screenshots and Practical Evidence

## 6. Screenshots and Practical Evidence

The following screenshots provide evidence of my practical work during the TryHackMe Linux Fundamentals Part 1 room.

### Screenshot 1
![Screenshot 1](screenshots/Screenshot%201.png)

### Screenshot 2
![Screenshot 2](screenshots/Screenshot%202.png)

### Screenshot 3
![Screenshot 3](screenshots/Screenshot%203.png)

### Screenshot 4
![Screenshot 4](screenshots/Screenshot%204.png)

### Screenshot 5
![Screenshot 5](screenshots/Screenshot%205.png)

## 7. What I Learned

Through this exercise, I developed a better understanding of the Linux command-line environment.
I learned how to navigate directories, list files, read file contents, search for specific information, and redirect command output into files.
I also learned the importance of understanding commands rather than simply memorizing their syntax.
These skills provide a foundation for further learning in Linux system administration and cybersecurity.

## 8. Conclusion
Completing Linux Fundamentals Part 1 helped me build practical Linux knowledge and improve my confidence when working with the terminal.
I will continue developing these skills through additional Linux exercises and cybersecurity laboratories.

**Platform:** TryHackMe  
**Room:** Linux Fundamentals Part 1  
**Category:** Linux Fundamentals / Cybersecurity  
**Documentation:** Practical learning notes and screenshots
