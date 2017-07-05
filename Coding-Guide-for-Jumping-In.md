Matrix computation is a large topic with subjects ranging from trivial to scary. I certainly welcome (and desperately need) anyone to help out, provided you have a fairly solid background in both mathematics and Java programming. But hey, don't take the requirements too high. I don't know all the topics to the state-of-the-art myself, so this is also a learning process for me. However before jumping in, there is level of standard and consistency that I would like to maintain.

# Read [Facade.java](https://github.com/ykechan/jacobi/blob/master/jacobi/src/main/java/jacobi/api/annotations/Facade.java), [Implementation.java](https://github.com/ykechan/jacobi/blob/master/jacobi/src/main/java/jacobi/api/annotations/Implementation.java) and [Functor.java](https://github.com/ykechan/jacobi/blob/master/jacobi/src/main/java/jacobi/core/facade/Functor.java)

Matrix operations are often complex enough to warrant its own implementation class, however programmers may find it difficult to search through the implementation classes and figure out how to use it. This little framework I called Facade provide grouping of different functions into a module (as an interface), and invoke the annotated implementation class by proxy. For extension of features, create a new facade and link methods to your implementation.

# Can we use Spring/Guava/&lt;insert your favorite framework here&gt;

Jacobi is supposed to be a library, and keeping it lightweight is definitely beneficial. Also, I want to avoid it collide with the client's favorite framework. Besides, think twice about it and you probably wouldn't need that here anyway.

# No tabs, 4 space indentation
Please.

# Testability
It is a big feature that Jacobi is testable and verifiable. For new functions or implementations, please write Unit test cases. Please incorporate the test cases in a pre-demonstrated spreadsheet, and verify the input and output. In that way the test cases are humanly readable and verifiable using external software, and has been made easy using existing framework. Please follow other test cases.

# Protected over private
For testability again, most methods are protected instead of strictly private. In Java protected are accessible within package, making classes easily mocked and verified step by step. Fields are recommended to be private though.

# Test Driven Development
Tests are not necessarily written first, but recommended to write in parallel with the implementation code. 

# [Composition over Inheritance](https://en.wikipedia.org/wiki/Composition_over_inheritance)
Hard lesson learned: classes with deep inheritance graph is difficult to comprehend let alone maintain. Try not to inherit a concrete class. One level is sufferable but requires considering twice. Serious thinking needed for two level inheritance. Please don't go deeper than that. 

# Private fields at the bottom
This is not actually a hard requirement, just something I usually do. 

That's all folks!