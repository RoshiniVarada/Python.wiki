# Python

## ICP-3

### Inheritance,Numpy and BeautifulSoup

### Objective

To understand the advanced oops concepts in Python.
#Tasks

1.Inheritance and Constructor instances.

2.Web parsing with the help of Beautiful soup or bs4

3.To use Numpy library to access all the properties in python

### Softwares Required:

1.Python 3 or Python 2


### Tasks performed:

**1.Inheritance and Constructor instances**

**Constructor:**

   def __init__(self, name, surname,salary, department):

        self.name = name

        self.surname = surname

        self.salary = salary

        self.department = department

        Employee.averageSal(salary)

**Inheritance:**

  class permanentEmployee(Employee):

    def __init__(self, name, surname, salary, department):

        Employee.__init__(self, name, surname, salary, department)



And the output can be visualised as follows.

![](https://github.com/RoshiniVarada/Python/blob/master/ICP3/Outputs/Employee-output.PNG)



**2.Web parsing with the help of Beautiful soup or bs4**

1.Import BeautifulSoup from bs4.
2.Identify the url for parsing.
3.Then identify the tags and identify the href link of every tag and write it to an output file.

**Code:**

Link=requests.get("https://en.wikipedia.org/wiki/Deep_learning")

Bsoup=BeautifulSoup(Link.text,"html.parser")

print(Bsoup.find('title').string)

outfile=open('output.txt','a+',encoding='utf-8')


And the output can be visualised as follows.

![](https://github.com/RoshiniVarada/Python/blob/master/ICP3/Outputs/Beautifulsoup-output.png)

**The output file is generated as follows.**

https://github.com/RoshiniVarada/Python/blob/master/ICP3/Scripts/output.txt


**3.To use Numpy library to access all the properties in python**

1.To generate numbers from range 1 to 20 randomly linspace is used.

2.To reshape the array to 4 rows and 5 columns the reshape is used.

3.To identify the maximum element in every row axis=1 and max are used.

And the output can be visualised as follows.

![](https://github.com/RoshiniVarada/Python/blob/master/ICP3/Outputs/Numpy-output.PNG)

















