1.	Why is Java called the “Platform Independent Programming Language”?

       *   A Java source code is compiled to bytecode by using Javac as a compiler and translated into machine language by Java virtual machine, which means  Java allows any program that complies by using JVM can be run on any operating systems.

2.	What is the difference between JDK and JRE?                                                   
       *  Java Runtime Environment or JRE is only used for executing any program that compiled by Java virtual machine, but Java Development Kit or JDK includes every feature, such as a compiler, JavaDoc, and others that provide developers to develop and access the java source code.
3.	What are the primitive data types supported by Java? What is “Autoboxing and Unboxing”?
-	There are 8 types of the primitive data types in Java, such as Boolean, Char, Byte, Short, Int, Long, Float, and Double
-	Autoboxing is defining any value by changing the data types automatically, no need to casting, and other ways are called Unboxing.
4.	What does the “static” keyword as seen in “public static void main(String[] args)” mean?
       *  The variable or method that uses static keyword, which means we can use this variable from another class or method, and no need to declare a new object of the class. For example, one object that uses the same static variable has changed the value, so the other objects that use this variable are also changed.
5.	Why can’t you access “non-static variables” in the “static” context?
      * Java will not know that variable if you try to access the variable that not static, java compiler will complain because they can only access the variable inside the method.
6.	What is a constructor? What does a “default constructor” look like?
      *	The constructor in Java is the thing that is used to initialize the object. The default constructor is the constructor that has no any parameter. For example, public ContructorTest () {}

7.	 What is the difference between String s1 = new String(“CSC105”); and String s2 = “CSC105”;?
      * In the first case is declare string by using “new” keyword the JVM will create a new String object that point to s1, and the second case also make the pointer point to s2, so they stored the value in a difference place. If you try to compare between s1 and s2 with equals() the result will be true, when you compare them with == sign the result will be false, because the equals() it check on the string, but compare with == sign it will check the place that string  is stored, so the result is false.
8.	What is the difference between the “==” operator and the “equals” method?
-	“==” sign is used for checking the value that stored in the same place in memory.
-	“equals” method is used for checking the information that stored in the object.
9.	What is the difference between the “String”, “StringBuilder”, and “StringBuffer” classes?
     *  The string object can’t be changed, but objects of the StringBuffer and StringBuilder they can be changed, and StringBuilder is faster than StringBuffer.
10.	  What is the difference between the “final” keyword and the “finally” keyword?
     *  “final” keyword used to declare the variable and that variable can’t be changed, but “finally” keyword it used for place or run the important code.
11.	 What are Java’s “enum” classes?
     * “enum” is the class that can declare the data without sign or casting. The data that should declare in this class, such as sex, grades, color.
12.	What are the basic “Interfaces” of the Java Collections Framework (JCF)?
     * The classes or method that has already provide in Java. The “Interfaces” of the Java Collections Framework (JCF) can hold many types of collections in the same variable.

