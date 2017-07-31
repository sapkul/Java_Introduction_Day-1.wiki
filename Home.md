https://github.com/sbtalk71/wf-java

Specification: 
Divide the compilation in two steps:
1.	API – Application programming interface

2.	SPI
In c++, when we compile the code we get the machine code e.g .exe, binary etc
C/C++ -- Compile ---------- machine code
Sun microsystem invented a language JAVA – where we write a code just like c++ but after compile it creates a byte code (intermediate code)
Java  --> Compile ---------- byte code
Smaller piece of software JVM is created and then byte code can be executed on JVM and JVM can be installed on different hardware (Intel/ ppc etc)
JVM can be created by anyone as JVM is dependent on the specification.
Different companies prepared JVM for follows:
1.	Intel
2.	IBM power PC (PPC)
3.	Solaris Spark 
Byte code serves as input to the JVM (4, 5 JVM are in market)
In java, when we compiles application it creates a byte code and this runs thru JVM (java virtual machine) (JVM behaves like a machine but it’s a piece of code). Byte code runs within JVM as we are no more dependent on targeted operating systems.


Java is platform neutral and architecture neutral
Memory allocation is done by garbage collection.
Objects are not used by program garbage collection will release it.
Whenever JVM starts it gets a memory reserve called as heap (garbage collections scans heap periodically) 



JVM like a container
Code is getting stored in OS – same code needs to go to JVM container – this process of copying file from OS to JVM called class loading. – class Loader
Bytecode verifier - 
Execution engine – this will convert code to byte code
Interpreter and JIT are platform dependent as it has to know for which OS/platform it has to create byte code.
Interpreter – compiles code line by line 
A.java -> complies to A.class ->> this class file needs to be converted to machine code as sometimes we need it to run in UNIX or WINDOWS etc.
Compiler and then RUN TIME (here interpreter is there to change .class to platform dependent)
JVM – is a specification based – when code is compiled then JVM will look for Hotspot (functions which are getting called multiple times). JIT will automatically decides which needs to be implemented.

	Java –version
Gives Client VM
	Java –server –version
Gives server VM
Client VM – automatically Interpreter will be used in JVM
Server VM – automatically JIT will be used in JVM


Distributed application/programming:
Where a single application e.g. bank application
Mobile/web – first node
Web Server – second node
So on as lots of nodes are used (lots of software library) 
WORA – Write once Run Anywhere




Java: 
1.	Java ME (mobile devices edition)
a.	Android uses ME
2.	JAVA SE (base java language)
i.	Banking uses SE with EE (set of libraries which is used to work on distributed network)
3.	JAVA EE (enterprise Edition)

We need JAVA development then use JAVA DEV KIT (JAVA SE)
This dev kit contains - JDK 
1.	JRE
2.	Dev tool (java c)
To run JAVA 
1.	we need JRE

JAVA_HOME – contains Java installation files
JAVA_HOME is - C:\Program Files\Java\jdk1.8.0_131
PATH – We are updating operating system path with adding Java path
PATH = %PATH%; %JAVA_HOME%\bin
Bin- path where executable are stored
To work in java we have to set environment variable.
 
 

User variable adding for 
JAVA_HOME = C:\Program Files\Java\jdk1.8.0_131
PATH = %PATH%; %JAVA_HOME%\bin
Even though we have a PATH variable in system variable. user variable will take preference over system variable.

https://github.com/sapkul/Java_Introduction_Day-1.git


RULES:
1.	Class names starts with a capital letter
2.	Functions are called Method in JAVA
3.	Main is a method – which is important to start 
4.	Class used to define function and data
5.	Statements like system.out.println()
6.	A method has an identifier() braces
7.	class is loaded to JVM and main method needs to be there with proper signature.
File extension should be visible -> go to explorer -> options-> selected option should be unchecked
 

Example –
class Demo{
public static void main(String[] args){
system.out.println("Hello World");
}
}
Save it in notepad as "Demo.java"
Compile – javac Demo.java
Run – java Demo

===============================================================

