# Evidence and Knowledge

This document includes instructions and knowledge questions that must be completed to receive a *Competent* grade on this portfolio task.

## 1. Required evidence

### 1.1. Answer all questions in this document

- Each answer should be complete, well-articulated, and within the specified word count limits (if added) for each question.
- Please make sure **all** external sources are properly cited.
- You must **use your own words**. Please include your full chat transcripts if you use generative AI in any way.
- Generative AI hallucinates, is not an authoritative source

### 1.2. Make all the required modifications to the code

- Please follow the instructions in this document to make the changes needed to the code.

- When requested to upload evidence, upload all screenshots to `screenshots/` and embed them in this document. For example:

```markdown
![Example Running Code](screenshots/screenshot1.png)
```

![Sample](screenshots/sample.png)
> Note the `!`, and the use of a relative path.

- You must upload the code into your GitHub repository.
- While you can use a branch, your code should be in main when you submit.
- Upload a zip of this repository to Blackboard when you are ready to submit.
- You will be notified of your result via Blackboard
- However, if using GitHub classrooms, you may also receive additional feedback on GitHub directly

### 1.3. Optional: Use of Raspberry Pi and SenseHat

Raspberry Pi or SenseHat is **optional** for this activity. You can use the included `sense_hat.py` file to simulate the SenseHat on your computer.

If you use a Pi, please **delete** the `sense_hat.py` file.

### 1.4. Accessible version of the code

This project relies on visual patterns that appear on an LED matrix. If you have any accessibility requirements, you can use the `udl/accessible` branch to complete the project. This branch provides an accessible code version that uses text-based patterns instead of visual ones.

Please discuss this with your lecturer before using that branch.

## 2. Specific Tasks & Questions

Address the following tasks and questions based on the code provided in this repository.

### 2.1. Set up the project locally

1. Fork this repository (if not using GitHub Classrooms)
2. Clone your repository locally
3. Run the project locally by executing the `main.py` file
4. Evidence this by providing screenshots of the project directory structure and the output of the `main.py` file

![Local Execution (INSERT YOUR SCREENSHOT)](screenshots/CREATE_A_SCREENSHOT_OF_YOUR_local_setup.png)

If you are running on a Raspberry Pi, you can use the following command to run the project and then screenshot the result:

```bash
ls
python3 main.py
```

### 2.2. Fundamental code comprehension

 Answer each of the following questions **as they relate to that code** supplied by in this repository (ignore `sense_hat.py`):

1. Examine the code for the `smiley.py` file and provide  an example of a variable of each of the following types and their corresponding values (`_` should be replaced with the appropriate values):

   | Type                    | name   | value     |
   | ----------              |--------|-----------|
   | built-in primitive type | dimmed | True      |
   | built-in composite type | YELLOW | 255,255,0 |
   | user-defined type       | Y      | 255,255,0 |

2. Fill in (`_`) the following table based on the code in `smiley.py`:

   | Object                   | Type   |
   | ------------             |--------|
   | self.pixels              | list   |
   | A member of self.pixels  | tupple |
   | self                     | class  |

3. Examine the code for `smiley.py`, `sad.py`, and `happy.py`. Give an example of each of the following control structures using an example from **each** of these files. Include the first line and the line range:

   | Control Flow | File      | First line | Line range |
   | ------------ |-----------|------------|------------|
   |  sequence    | smiley.py | 17         | 17-26      |
   |  selection   | sad.py    | 26         | 26-29      |
   |  iteration   | happy.py  | 21         | 21-22      |

4. Though everything in Python is an object, it is sometimes said to have four "primitive" types. Examining the three files `smiley.py`, `sad.py`, and `happy.py`, identify which of the following types are used in any of these files, and give an example of each (use an example from the code, if applicable, otherwise provide an example of your own):

   | Type                    | Used?     | Example                |
   | ----------------------- |-----------|------------------------|
   | int                     | smiley.py | YELLOW = (255, 255, 0) |
   | float                   | happy.py  | delay=0.25             |
   | str                     | -         | prog_lang = "Python"   |
   | bool                    | smiley.py | dimmed = True          |

5. Examining `smiley.py`, provide an example of a class variable and an instance variable (attribute). Explain **why** one is defined as a class variable and the other as an instance variable.

> Class Variable in Class Smiley is YELLOW
>
> Instance Variable is self.pixels

6. Examine `happy.py`, and identify the constructor (initializer) for the `Happy` class:
   1. What is the purpose of a constructor (in general) and this one (in particular)?

   > The constructor for 'Happy' class is defined by "def __init__(self)".
   > A constructor is created within an object; thus when the object is called for in a programme
   > the instance variables defined in the object also gets created with the class. 
   > In this instance the Happy class has two instance variable object defined self.draw_mouth() and self.draw_eyes().
   > When class happy is called for in main.py; happy.draw_mouth() and happy.draw_eyes() is called for and executed.  
   >
   2. What statement(s) does it execute (consider the `super` call), and what is the result?

   > super().__init__() will call for class Smiley in Happy class.
   > next it will execute the other objects defined i.e. happy.draw_mouth() and happy.draw_eyes()
   > The end result would be a happy smiling face on the screen.
   >
### 2.3. Code style

1. What code style is used in the code? Is it likely to be the same as the code style used in the SenseHat? Give to reasons as to why/why not:

> Code style used is PEP 8
> This is evident by the naming of class and variables; draw_mouth(), draw_eyes()
> Sense_hat uses similar naming convention like rgb_values,  initial_rgb_values, led_matrix
> Also, both codes have indentation and "comments" defining function of the code.

2. List three aspects of this convention you see applied in the code.

> Naming convention for class first letter Capitalised, variable in lowercase 
> Imports at the start of the programme
> use of comments detailing the purpose of the code and logic
>

3. Give two examples of organizational documentation in the code.

> example 1 - """Mock SenseHAT class. If you have access to a SenseHAT (either via a Raspberry Pi or a SenseHAT emulator), you can use the real SenseHAT class instead of this one.)
To do that DELETE this file so that it will not shadow the sense_hat class installed in your system.
You do not need to understand this code to use it for the smiley exercise"""
>
> example 2 - """Demonstrates the use of the Smiley class and its subclasses.
If you have access to a SenseHAT (either via a Raspberry Pi or a SenseHAT emulator), you can use the real SenseHAT class instead of the mock SenseHAT class.
That is, delete the sense_hat.py file that is included in this bundle."""

### 2.4. Identifying and understanding classes

> Note: Ignore the `sense_hat.py` file when answering the questions below

1. List all the classes you identified in the project. Indicate which classes are base classes and which are subclasses. For subclasses, identify all direct base classes.
  
  Use the following table for your answers:

| Class Name | Super or Sub? | Direct parent(s) |
|------------|---------------|-----------------|
| Smiley     | Super         | -               |
| Happy      | Sub           | Smiley          |
| Sad        | Sub           | Smiley          |
| Blinkable  | Super         | -               |

2. Explain the concept of abstraction, giving an example from the project (note "implementing an ABC" is **not** in itself an example of abstraction). (Max 150 words)

> Concept of abstraction is to hide complex workings of the code in the main programme. This is done by breaking down the code 
> into classes and calling the classes in the main programme.
> In the Smiley face example most of the programme for smiley face is defined in sense_hat.py whcih is importe
> into Smiley class and necessary object variables are passed to it to give the desired output.

3. What is the name of the process of deriving from base classes? What is its purpose in this project? (Max 150 words)

> Process of deriving from base classes is called inheritance. 
> It purpose is to allow code reusability and inherit everything that is defined within the class.

### 2.5. Compare and contrast classes

Compare and contrast the classes Happy and Sad.

1. What is the key difference between the two classes?
   > Happy Class inherits from class Smiley and Blinkable while Sad class inherits only from Smiley
   > There is difference in the pixels passed to function draw_mouth()
   > Execution of happy class also executes blinking but doe sad class there is not blinking. 
   >
2. What are the key similarities?
   > Key similarity is the draw_eyes() function and also both inherits smiley class. 
   >
3. What difference stands out the most to you and why?
   > Your answer here
   >
4. How does this difference affect the functionality of these classes
   > Your answer here
   >

### 2.6. Where is the Sense(Hat) in the code?

1. Which class(es) utilize the functionality of the SenseHat?
   > Class smiley utilises functionality of Sensehat
   >
2. Which of these classes directly interact with the SenseHat functionalities?
   > Class smiley uses functionality of sensehat directly eg calling variable instance 
   > of sensehat in Smiley class "self.sense_hat.low_light = dimmed"
   >
3. Discuss the hiding of the SenseHAT in terms of encapsulation (100-200 Words)
   > In smiley class sensehat class is encapsulated by defining instance variable of it.
   > As a result when Smiley class is called in Happy class and Sad Class,
   > functionality of Sensehat class can be called upon in this programme without exactly knowing 
   > how Sensehat works. 
   >

### 2.7. Sad Smileys Can’t Blink (Or Can They?)

Unlike the `Happy` smiley, the current implementation of the `Sad` smiley does not possess the ability to blink. Let's first explore how blinking has been implemented in the Happy Smiley by examining the blink() method, which takes one argument that determines the duration of the blink.

**Understanding Blink Mechanism:**

1. Does the code's author believe that every `Smiley` should be able to blink? Explain.

> No the smiley face defines the pixelated base using Y and O.
> Eyes, Mouth and Blinking is defined in class where Smiley class is called in.  


2. For those smileys that blink, does the author expect them to blink in the same way? Explain.

> Blinking is only defined in Happy class, and also it blinks only once when the program is run.
> The time delay is set at 0.25 unless changed or iterated in a loop the author expect blink in the same way. 
>

3. Referring to the implementation of blink in the Happy and Sad Smiley classes, give a brief explanation of what polymorphism is.

> Polymorphism in programming is a concept where in you called upon a method in different objects and 
> the output is dependent on the object. In the Smiley example both Happy class and Sad Class uses Smiley class
> to draw Happy face and Sad face respectively.
>

4. How is inheritance used in the blink method, and why is it important for polymorphism?

> The blink method is defined in Happy Class but also uses variables from the Smiley class.
> Thus using polymorphism the variables and methods defined in Smiley class is used in blink method in Happy class.
>
1. **Implement Blink in Sad Class:**

   - Create a new method called `blink` within the Sad class. Ensure you use the same method signature as in the Happy class:

   ```python
   def blink(self, delay=0.25):
        self.draw_eyes(wide_open=False)
        self.show()
        time.sleep(delay)
        self.draw_eyes(wide_open=True)
        self.show()
   ```
2. **Code Implementation:** Implement the code that allows the Sad smiley to blink. Use the implementation from the Happy Smiley as a reference. Ensure your new method functions similarly by controlling the blink duration through the `delay` argument.

3. **Testing the Implementation:**

- Test the new blink functionality on your Raspberry Pi or within the Python classes provided. You might need to adjust the `main.py` script to incorporate Sad Smiley's new blinking capability.

Include a screenshot of the sad smiley or the modified `main.py`:

import time

from sad import Sad

def main():
    smiley = Sad()
    smiley.show()

    time.sleep(1)

    smiley.blink()

if __name__ == '__main__':
    ############################################################
    # Uncomment the lines below only if you have multi-processing issues
    # from multiprocessing import freeze_support
    # freeze_support()
    ############################################################
    main()

- Observe and document the Sad smiley as it blinks its eyes. Describe any adjustments or issues encountered during implementation.

  > For Sad smiley default eye pixel is Yellow and that changes to blank and back to Yellow.
  > Thus after one blink eyes are yellow thus assuming eyes are closed.

  ### 2.8. If It Walks Like a Duck…

  Previously, you implemented the blink functionality for the Sad smiley without utilizing the class `Blinkable`. Assuming you did not use `Blinkable` (even if you actually did), consider how the Sad smiley could blink similarly to the Happy smiley without this specific class.

  1. **Class Type Analysis:** What kind of class is `Blinkable`? Inspect its superclass for clues about its classification.

  > Blinkable is abstract class

  2. **Class Implementation:** `Blinkable` is a class intended to be implemented by other classes. What generic term describes this kind of class, which is designed for implementation by others? **Clue**: Notice the lack of any concrete implementation and the naming convention.

  > from abc import ABC, abstractmethod; where abc stands for Abstract base class.

  3. **OO Principle Identification:** Regarding your answer to question (2), which Object-Oriented (OO) principle does this represent? Choose from the following and justify your answer in 1-2 sentences: Abstraction, Polymorphism, Inheritance, Encapsulation.

  > Inheritance, as BLinkable defines method blink() and when it is inherited in Happy Class, method blink() is defined again for the class. 

  4. **Implementation Flexibility:** Explain why you could grant the Sad Smiley a blinking feature similar to the Happy Smiley's implementation, even without directly using `Blinkable`.

  > In Sad Class blink is defined as a method and thus when called upon in main it gets executed.
  > In Happy Class Blinkable Class is imported and inherited abstract blink function is overridden with blink function in Happy class.
  > if blink function is not defined in Happy class it the programme will not work.

  5. **Concept and Language Specificity:** In relation to your response to question (4), what is this capability known as, and why is it feasible in Python and many other dynamically typed languages but not in most statically typed programming languages like C#? **Clue** This concept is hinted at in the title of this section.

  > This capability is known as duck typing and it is feasible in Python as it is designed as a dynamic programming language that 
  > relies on object behavior and not its type. This also helps in developing polymorphism programming.

  ***

  ## 3. Refactoring

  ### 3.1. Does a Smiley Have to Be Yellow?

  While our current implementation predominantly features yellow smileys, emotional expressions like sickness or anger typically utilize colors like green, red, or orange. We'll explore the feasibility of integrating these colors into our smileys.

  1. **Defined Colors and Their Location:**

     1. Which colors are defined and in which class(s)?
        > Colurs White, green, red, yellow and blank (black) is defined in class Smiley.
     2. What type of variables hold these colors? Are the values expected to change during the program's execution? Explain your answer.
        > Composite class variables hold these colours in the form of RGB values. They are not expected to change.  
     3. Add the color blue to the appropriate class using the appropriate format and values.
        > BLUE (0,0,255)    

  2. **Usage of Color Variables:**

     1. In which classes are the color variables used?
        > Colour variables are used in Smiley Class primarily but also is inherited in class Happy and Sad

  3. **Simple Method to Change Colors:**
  4. What is the easiest way you can think to change the smileys to green? Easiest, not necessarily the best!
     > Changing value of Y in Smiley class from self.YELLOW to self.GREEN

  ### 3.2. Flexible Colors – Step 1

  Changing the color of the smileys once is straightforward, but it isn't very flexible. To facilitate various colors for smileys, it is advisable not to hardcode values in any class. This approach was identified earlier as a necessary change. Let's start by removing the built-in assumptions about color in our classes.

  1. **Add a method called `complexion` to the `Smiley` class:** Implement this instance method to return `self.YELLOW`. Using the term "complexion" instead of "color" provides a more abstract terminology that focuses on the meaning rather than implementation.
  > def complexion(self):
  >      return self.YELLOW

  2. **Refactor subclasses to use the `complexion` method:** Modify any subclass that directly accesses the color variable to instead utilize the new `complexion` method. This ensures that color handling is centralized and can be easily modified in the future.
  > for pixel in eyes:
  >      self.pixels[pixel] = self.BLANK if wide_open else self.complexion()

  3. **Determine the applicable Object-Oriented principle:** Consider whether Abstraction, Polymorphism, Inheritance, or Encapsulation best applies to the modifications made in this step.
  > Abstraction as we are introducing complexion() method and refactoring sublcasses to use it instead of directly accessing colour variables

  4. **Verify the implementation:** Ensure that the modifications function as expected. The smileys should still display in yellow, confirming that the new method correctly replaces the direct color references.

  This step is crucial for setting up a more flexible system for color management in the smiley display logic, allowing for easy adjustments and extensions in the future.

  ### 3.3. Flexible Colors – Step 2

  Having removed the hardcoded color values, we now enhance the base class to support dynamic color assignments more effectively.

  1. **Modify the `__init__()` method in the `Smiley` class:** Introduce a default argument named `complexion` and assign `YELLOW` as its default value. This allows the instantiation of smileys with customizable colors.

  2. **Introduce a new instance variable:** Create a variable called `my_complexion` and assign the `complexion` parameter to it. This step ensures that each smiley instance can maintain its own color state.

  3. **Rationale for `my_complexion`:** Using a distinct instance variable like `my_complexion` avoids potential conflicts with the method parameter names and clarifies that it is an attribute specific to the object.

  4. **Bulk rename:** We want to update our grid to use the value of complexion, but we have so many `Y`'s in the grid. Use your IDE's refactoring tool to rename all instances of the **symbol** `Y` to `X`. Where `X` is the value of the `complexion` variable. Include a screenshot evidencing you have found the correct refactor tool and the changes made.

  ![Bulk Rename](screenshots/bulk_rename.png)

  5. **Update the `complexion` method:** Adjust this method to return `self.my_complexion`, ensuring that whatever color is assigned during instantiation is what the smiley displays.

  6. **Verification:** Run the updated code to confirm that Smileys still defaults to yellow unless specified otherwise.

  ### 3.4. Flexible Colors – Step 3

  With the foundational changes in place, it's now possible to implement varied smiley colors for different emotional expressions.

  1. **Adjust the `Sad` class initialization:** In the `Sad` class's initializer method, change the superclass call to include the `complexion` argument with the value `self.BLUE`, as shown:

     ```python
     super().__init__(complexion=self.BLUE)
     ```

  2. **Test color functionality for the Sad smiley:** Execute the program to verify that the Sad smiley now appears blue.

  3. **Ensure the Happy smiley remains yellow:** Confirm that changes to the Sad smiley do not affect the default color of the Happy smiley, which should still display in yellow.

  4. **Design and Implement An Angry Smiley:** Create an Angry smiley class that inherits from the `Smiley` class. Set the color of the Angry smiley to red by passing `self.RED` as the `complexion` argument in the superclass call.

  ***
