# Python

## ICP-1

### Basics of Python

### Objective

To understand the basics of python and perform the following tasks.

1.Stating the differences between Python 2 and Python 3 

2.(i).To write a program to delete the two characters in a string and reversing the other characters left after deletion

2.(ii).To take two numbers as the input from the user and to perform the arithmetic operations on the same.

3.To take the string as an input and replace the every occurence of python text as "pythons".

### Softwares Required:

1.Python 3 or Python 2

2.Github

3.Anaconda

4.Pycharm

### Implementation:

(i).Install the required softwares required (Installing python 3 or 2) is required.

(ii).Incase if the task is to be performed in pycharm create the project in pycharm and create the required python files and add the default python interpreter(either python 2 or 3).

(iii).Then run the files and commit the files to github using github desktop or gitbash.

### Tasks to be performed:

**1.Stating the differences between Python 2 and Python 3**

Print the differences using a simple print statement as follows.


print("Difference between Python2 and Python3: \n"
      "1.In Python 3 as keyword s used while handling the exceptions.\n"
      "2. Print statement difference:- In python3 version we will use braces where as in python 2 print statement is used without braces.\n"
      "3. Encoding difference where Python 2 use ASCII str types seperate unicode () but no byte type and Python 3 uses Unicode and 2 byte classes\n"
      "4. Python 3 tends to run slower than Python 2\n"
      "5. In Python 3 type error is raised when we try to compare unorderable types.")


And the output can be visualised as follows.

![](https://github.com/RoshiniVarada/Python/blob/master/ICP1/outputs/output%20Differences.PNG)



**2.(i).To write a program to delete the two characters in a string and reversing the other characters left after deletion.**

This can be done by taking the input and deleting the last two characters and reversing the others.

input = input("Enter input of the string:")
output = input[:-2]
print("Output:",output[::-1])

And the output can be visualised as follows.

![](https://github.com/RoshiniVarada/Python/blob/master/ICP1/outputs/output%20del%20and%20reverse.PNG)


**2.(ii).To take two numbers as the input from the user and to perform the arithmetic operations on the same.**

The arithmetic operations can be done by taking two inputs as follows.

input1 = int(input("Enter input number 1:"))
input2 = int(input("Enter input number 2:"))
print("Sum:",input1+input2)
print("Mutiplication:",input1*input2)
print("Subraction:",input1-input2)
print("Division:",input1/input2)

And the output can be visualised as follows.

![](https://github.com/RoshiniVarada/Python/blob/master/ICP1/outputs/output%20arith-operations.PNG)


**3.To take the string as an input and replace the every occurrence of python text as "pythons".**

This can be done by taking the input from the user and replacing the python text with pythons.The code is as follows.

input = input("Enter the text to replace:")
print("Output:",input.replace("python","pythons"))

And the output can be visualised as follows.

![](https://github.com/RoshiniVarada/Python/blob/master/ICP1/outputs/python%20replace.PNG)


**Youtube Video link:**

https://youtu.be/S-HT2wdozeM








