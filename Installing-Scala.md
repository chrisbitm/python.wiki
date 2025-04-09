Java Development Kit (JDK) includes everything you need to Write, Compile, and Run Java programs. It has a compiler called `javac`, Libraries, Java Runtime Environment (JRE), and other development tools. It is for programmers who want to create Java applications.

Scala is a powerful programming language that blends Object-Oriented and Functional Programming Paradigms. It was designed to be concise, expressive, and scalable, addressing some of the limitations of Java.  It runs on the Java Virtual Machine (JVM) which is a component of the JRE.

To install the **JDK** and **Scala**, follow these steps:

### **Installing the JDK**
1. **Download the JDK**: Visit [[Oracle's JDK download page](https://www.oracle.com/java/technologies/javase-downloads.html)](https://www.oracle.com/java/technologies/javase-downloads.html) or use OpenJDK from [[Adoptium](https://adoptium.net/)](https://adoptium.net/).
2. **Install the JDK**: Run the installer and follow the on-screen instructions.
3. **Set up environment variables**:
   - Add `JAVA_HOME` to your system variables.
   - Update the `PATH` variable to include the JDK's `bin` directory.
4. **Verify installation**: Open a terminal and run:
   ```batch
   java -version
   ```





### **Installing Scala**
1. **Use [Coursier](https://www.scala-lang.org/download/) (Recommended)**:
   - Download and install Scala using [Coursier](https://www.scala-lang.org/download/).
   - Run the following command in your terminal:
     ```sh
     brew install coursier/formulas/coursier && cs setup
     ```
   - On Windows, download and execute the Scala installer from [[Scala's official site](https://www.scala-lang.org/download/)](https://www.scala-lang.org/download/).
2. **Verify installation**:
   - Run:
     ```sh
     scala -version
     ```
   - You should see output confirming the installed Scala version.

For a more detailed guide, check out [[Scala's official documentation](https://docs.scala-lang.org/getting-started/index.html)](https://docs.scala-lang.org/getting-started/index.html). Let me know if you need help with any step! 🚀