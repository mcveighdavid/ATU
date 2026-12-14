# Object Orientation

The programming language SIMULA was developed in the 1960s and introduced many OO concepts for the first time. In the 1970s, Smalltalk progressed this concept. Around 1979, Bjarne Stroustrup integrated object-oriented programming into C and created C++. In the 1990s, when the Sun Microsystems developed Java, it could best be seen as a simplified version of C++, with more housekeeping built in.&#x20;

Much of what we do in technology depends on _abstraction_. I can buy a little module called a GPS which contains hardware and software which does stuff! We refer to something like this which hides its complexity as a _black box_.&#x20;

Object orientation takes the ideas behind functional programming one step further. It creates an interface to expose the data (properties) the user needs to see, and the operations (methods) which the user needs to execute. This detail is all hidden in a template (class). A class includes

* Declarations of variables for the object
* Declarations of operations the object will provide
* Function definitions that implement these operation

To utilize this, a programme creates an _instance_ of an object, we say a class is _instantiated_. Each object instance is created separately and runs separately, and instance variables exist for each instance.&#x20;

_Inheritance_ was another new concept. Imagine I am writing a Human Resource system for the University, and I create a people class. **If this is all new to you, do not worry too much about the syntax for now.**

```
class People():
    # Constructor, called whenever an instance of the class is created.
    def __init__(self) -> None:
        print("Running constructor for People")
        self.dob = None
        self.title = None
        self.first_name = None
        self.middle_initial = None
        self.surname = None  


    def find_age(self):
        pass
```

People have certain characteristics or properties (Name, DOB, etc.) that all people have. If I want to calculate someone’s age, I could have a method to get the days between DOB and today’s date. Students are people, but will have certain unique properties. The same is true of staff.

```
class Staff(People):
    def __init__(self) -> None:
        # Call back to the parent class
        print("Running constructor for Staff")
        People.__init__(self)
        self.staff_id = None
        self.start_date = None
        self.debug = True


    def length_of_service(self):
        if self.debug:
            print("Staff->Length_of_service")
        pass



class Student(People):
    def __init__(self) -> None:
        # Call back to the parent class
        print("Running constructor for Student")
        People.__init__(self)
        self.student_id = None
        self.start_date = None


    def length_of_attendance(self):
        print("Yoo hoo!")
        pass

```

By making the student class a sub-class of the person class, the student class can inherit all the properties and methods of the person class. All the properties and methods particular to students can be encapsulated in the student class. My staff class could also inherit the properties and methods of all people and have additional properties and methods specific to members of staff.&#x20;

But in a University, I may want to have different properties and methods depending on whether a staff member is academic or admin.

```
class AcademicStaff(Staff):
    def __init__(self) -> None:
        # Call back to the parent class
        print("Running constructor for AcademicStaff")
        Staff.__init__(self)
        self.primary_qualification = None
        self.academic_grade = None
   
    def academic_cbt(self):
        pass



class AdminStaff(Staff):
    def __init__(self) -> None:
        # Call back to the parent class
        print("Running constructor for AdminStaff")
        Staff.__init__(self)
        self.primary_qualification = None
        self.job_description = None
        self.department = None
   
    def academic_cbt(self):
        pass
```

And there are more complex concepts.&#x20;

Methods can be extended and overridden, look up the concept of _polymorphism_. In the example for functional programming, I mentioned a programme to parse navigation data. In 2021, I wrote an object-oriented programme for shipboard use using much of the same functional code. Due to added complexity, it was decided to code this using object-oriented techniques.&#x20;

Very simply, every instrument had an instrument class, holding all the properties and methods required for any instrument, such as the ability to validate a CRC. A sonar instrument was a subclass, which inherited the common properties and methods and added properties and methods specific to a sonar. Similar subclasses were written for GNSS satellite navigation instruments, Inertial Navigation (INS) instruments, etc.&#x20;

In Python, everything is an object, but we will see more of this in practical work.
