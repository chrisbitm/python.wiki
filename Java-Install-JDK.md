The Java Development Kit (JDK) includes everything you need to Write, Compile, and Run Java programs. It has a compiler called javac, Libraries, Java Runtime Environment (JRE), and other development tools. It is for programmers who want to create Java applications.

# **Installing the JDK**
1. **Download the JDK**: Visit [[Oracle's JDK download page](https://www.oracle.com/java/technologies/javase-downloads.html)](https://www.oracle.com/java/technologies/javase-downloads.html) or use OpenJDK from [[Adoptium](https://adoptium.net/)](https://adoptium.net/).
2. **Install the JDK**: Run the installer and follow the on-screen instructions.
3. **Set up environment variables**:
   - Add `JAVA_HOME` to your system variables.
   - Update the `PATH` variable to include the JDK's `bin` directory.
4. **Verify installation**: Open a Shell Prompt and run the bellow Command:
   ```batch
   java -version
   ```
   * If Java is Installed correctly, you will see something like this:
   ```
   java version "22.0.0" 2024-08-21 LTS
   Java(TM) SE Runtime Environment 22.9 (build 22.0.0+13-LTS)
   Java HotSpot(TM) 64-Bit Server VM 22.9 (build 22.0.0+13-LTS, mixed mode)
   ```