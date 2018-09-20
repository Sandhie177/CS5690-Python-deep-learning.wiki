
# Assignment 1:

## Introduction:

In the first four weeks of Python/deep learning class, we got to work with the basic functions of python software. The definition and working principle of Condition, Function, Loop, Set, List, Tuple, Class, Web parsing were the topics that we used for these classes. This assignment includes all of the things mentioned above. The first problem deals with the use of “Conditional Statement”. The second problem deals with the use of “File handling” and “Conditional Statement”. For solving the third problem, “Set” “List” and “Function” were used. The fourth problem works on the basis of “Class” and “Inheritance”. And the last problem is solely based on “Web parsing” and the use of library “BeautifulSoup”. The five parts of these assignment are described below.

### Problem 1:

**Objective:**
Search in a string and find the first non-repeated characters in that string.

**Description:**

* The code take the string as input.
* Two loops are used in code.
* For the first loop, it take the letters of the sentence one by one.
* Then it matches with the rest of the letters in the sentences in the second loop.
* If it finds any match, it increases the count.
* Then it matches if the number of count is one.
* If it is one, it prints the letter.

**Code:**

[Code for Assignment 1 Problem 1](https://github.com/Sandhie177/CS5690-Python-deep-learning/blob/master/Assignment_1/Assignment_1a_non_repeating_letter.py)
![Assignment 1 Problem 1 code](https://github.com/Sandhie177/CS5690-Python-deep-learning/blob/master/Assignment_1/Code%20and%20Output_snapshots/Assignment_1a_non_repeating_letter_code.PNG)

**Output:**
![Output for Assignment 1 Problem 1](https://github.com/Sandhie177/CS5690-Python-deep-learning/blob/master/Assignment_1/Code%20and%20Output_snapshots/Assignment_1a_non_repeating_letter_output.PNG)

**Evaluation:**

The code shows the exact input output relation that was mentioned in the assignment objective. Different types of strings were used for the validation if the code and it was able to find the first non-repeating letter from all of the string types.

### Problem 2:

**Objective:**
Program a code such to remove everything in the File1 which is inside File2.

**Description:**

* Here, two files File1 and File2 are opened for reading.
* And another file output is opened for writing.
* The words of File1 and File2 are seperated interms of spaces.
* Then the files are matched word by words.
* The match is case insensitive.
* The unmatched words are kept in a list.
* Then the words are printed in the output file one by one.

**Code:**

[Code for Assignment 1 Problem 2](https://github.com/Sandhie177/CS5690-Python-deep-learning/blob/master/Assignment_1/Assignment_1b_deletes_words_of_file.py)
![Assignment 1 Problem 2 code](https://github.com/Sandhie177/CS5690-Python-deep-learning/blob/master/Assignment_1/Code%20and%20Output_snapshots/Assignment_1b_deletes_words_of_file_code.PNG)


**Output:**

[Supporting docs for Assignment 1 Problem 2](https://github.com/Sandhie177/CS5690-Python-deep-learning/tree/master/Assignment_1/Assignment_1b_supporting_doc)
![Output for Assignment 1 Problem 2](https://github.com/Sandhie177/CS5690-Python-deep-learning/blob/master/Assignment_1/Code%20and%20Output_snapshots/Assignment_1b_deletes_words_of_file_output.PNG)

**Evaluation:**

The code generates the exact file which was supposed to be generated according to the objective. The matching operation is case insensitive as per instruction.

### Problem 3:

**Objective:**
Consider the following scenario. You have a list of students who are attending class "Python" and another list of students who are attending class "Web Application".Find the list of students who are attending “python” classes but not “Web Application”

**Description:**

* A function "list1" is declared which can take a list.
* Another function "Diff" is declared which takes tow lists as inputs and converts the lists into set and gives the difference of the lists.
* The function "list1" is called twice to take the input of the lists of the students who are taking "Python" and who are taking "Web application".
* The "Diff" function is called to get the list of the students who is attending the class "Python" but not "Web application"

**Code:**

[Code for Assignment 1 Problem 3](https://github.com/Sandhie177/CS5690-Python-deep-learning/blob/master/Assignment_1/Assignment_1c_list_of_students.py)
![Assignment 1 Problem 3 code](https://github.com/Sandhie177/CS5690-Python-deep-learning/blob/master/Assignment_1/Code%20and%20Output_snapshots/Assignment_1c_list_of_students_code.PNG)

**Output:**
![Output for Assignment 1 Problem 3](https://github.com/Sandhie177/CS5690-Python-deep-learning/blob/master/Assignment_1/Code%20and%20Output_snapshots/Assignment_1c_list_of_students_output.PNG)

Evaluation:

The input output relationship matches the exact requirement mentioned in the assignment problem. The code is written to be used with any number of input students. Instead of using the student list inside the code, we have taken the list as an variable input which makes the code more easier to use.

### Problem 4:

**Objective:**

Write a python program to create the following management systems. a. Hospital admission System (e.g. classes Patient, Doctor, Medical Admission Clerk, Book, Nurse,etc.). Your code should have: at least five classes, _init_ constructor in all the classes, show inheritance, one super call, Use of self,  Use of at least one private data member,  Use of multiple Inheritance.

**Description:**

* A Person class is defined which is to be used for inheritance by other classes. It has three attributes: name, age, sex.
* The class Patient is defined which inherits the properties of class Person. Also it has four new attributes: status, illness, insurance_name, policy_id.
* A Doctor class is declared which has the attributes doc_name, doc_age and expertise.
* A Nurse class is declared which inherits the properties of class Person. Also it has one new attribute: department.
* A Clerk class is declared which inherits the properties of class Person. And it has one new attribute: department.
* A Book class is declared which inherits the properties of class Patient and class Doctor. This is an example of multiple inheritance.
* _init_constructor is used in all the classes.
* Super call is used in the class Nurse.
* self is used in every class.
* Private data member is used during defining name of person.

**Code:**

[Code for Assignment 1 Problem 4](https://github.com/Sandhie177/CS5690-Python-deep-learning/blob/master/Assignment_1/Assignment_1d_hospital_admin_sys.py)
![Assignment 1 Problem 4 code 1](https://github.com/Sandhie177/CS5690-Python-deep-learning/blob/master/Assignment_1/Code%20and%20Output_snapshots/Assignment_1d_hospital_admin_sys_code1.PNG)
![Assignment 1 Problem 4 code 2](https://github.com/Sandhie177/CS5690-Python-deep-learning/blob/master/Assignment_1/Code%20and%20Output_snapshots/Assignment_1d_hospital_admin_sys_code2.PNG)
![Assignment 1 Problem 4 code 3](https://github.com/Sandhie177/CS5690-Python-deep-learning/blob/master/Assignment_1/Code%20and%20Output_snapshots/Assignment_1d_hospital_admin_sys_code3.PNG)

**Output:**

![Output for Assignment 1 Problem 4](https://github.com/Sandhie177/CS5690-Python-deep-learning/blob/master/Assignment_1/Code%20and%20Output_snapshots/Assignment_1d_hospital_admin_sys_output.PNG)

**Evaluation:**

The code contains all the required specifications. For the verification of the output, we have showed only one element per class. But it can be modified with any number of elements per class.

### Problem 5:

**Objective:**

Program a code which download a webpage contains a table using Request library, then parse the page using Beautifusoup library. You should save all the information of the table in a file. 

**Description:**

* At first, the required libraries are imported. "BeautifulSoup" for data parsing, "urllib" for importing the html file from a url link,"re" for regexp operation.
* The contents of the url is taken into a variable.
* BeautifulSoup is used for parsing the elements.
* A file is opened for writing the column elements.
* Table data is obtained for each tr tag which represents rows.
* Table header is extracted using regexp operation and kept in "match".
* Column elements with numbers are extracted using regexp operation and kept in "match1".
* Column elements with player name which has links are extracted using regexp operation and kept in "match2".
* Column elements with team name which has links are extracted using regexp operation and kept in "match3".
* Column elements with blank player name and team name  are extracted using regexp operation and kept in "match4".
* With if condition, header elements are placed in the file with appropriate column widths.
* With if condition, column elements of a row are placed in the file with appropriate column widths.
* With if condition, column elements of a row which has a blank player and team name are placed in the file with appropriate column widths.
* The output file is closed.

**Code:**

[Code for Assignment 1 Problem 5](https://github.com/Sandhie177/CS5690-Python-deep-learning/blob/master/Assignment_1/Assignment_1e_data_parsing_from_table.py)
![Assignment 1 Problem 5 code](https://github.com/Sandhie177/CS5690-Python-deep-learning/blob/master/Assignment_1/Code%20and%20Output_snapshots/Assignment_1e_data_parsing_from_table_code.PNG)

**Output:**

[Output file for Assignment 1 Problem 5](https://github.com/Sandhie177/CS5690-Python-deep-learning/tree/master/Assignment_1/Assignment_1e_output_file)
![Output for Assignment 1 Problem 5](https://github.com/Sandhie177/CS5690-Python-deep-learning/blob/master/Assignment_1/Code%20and%20Output_snapshots/Assignment_1e_data_parsing_from_table_output.PNG)

Evaluation:

The output file shows that the table elements are parsed properly. The code can be used for any kinds of links with the similar table elements and it can be modified to be used for a wide range of links containing tables. 

### Conclusion:
All the required problems were solved successfully during this assignment. Through this assignment, we got to work with the basic commands and properties of “Python”. For this assignment, we used the software “Anaconda”. And all the required files and videos are documented in the Github link:

[Link for all codes, videos and screenshots](https://github.com/Sandhie177/CS5690-Python-deep-learning/tree/master/Assignment_1)

[Youtube links](https://www.youtube.com/watch?v=6dKoydibprg&list=PLB2wNg44fzNK-aGFpg1DQqCdgyn8b2T9p)











