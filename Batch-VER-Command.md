The VER command in a batch file or Windows Command Prompt is used to display the current operating system version. It's quite straightforward and often appears in scripts to check compatibility or log system details.

# Usage

```BATCH
C:\Users\username> VER
```

The version displayed in the Image below may be different than the one that is currently installed on your System depending on your Operating System and Build.

![image](https://github.com/user-attachments/assets/0ec3a1d4-53ac-4447-8f61-89fd94c2080a)

# History
`VER` was included in early versions of MS-DOS to provide users with a quick and simple way to check their operating system version. At the time, this was important because applications and hardware drivers often had to be tailored to specific DOS versions.

## Evolution with Windows
As Windows evolved from its MS-DOS-based origins to modern NT-based systems, the `VER` command was retained for backward compatibility. Over time, it became a standard feature in the Windows Command Prompt.

In Windows NT and beyond, `VER` started providing more structured output, like the build number and version details, reflecting the operating system's shift to a more complex and feature-rich Environment.

## Key Role in Early Computing
Back in the day, `VER` played a critical role in debugging and system management. It allowed developers and system administrators to verify the operating environment, which was crucial when compatibility between software and hardware wasn’t as seamless as it is today.

## Longevity
Despite its simplicity, the `VER` command remains useful even now. Its persistence across decades demonstrates Microsoft's commitment to maintaining consistency in its command-line tools, ensuring older scripts and workflows continue to function.

The command has stood the test of time, adapting to the evolution of the Operating System (OS) while still staying true to its original purpose.
 
# Batch Integration
Here's an example of how you can integrate the `VER` command into a batch file, capturing and utilizing its output:

```batch
@echo off
REM Use the VER command to retrieve the OS version
for /f "tokens=*" %%a in ('ver') do set os_version=%%a

REM Log the OS version to a file
echo Operating System Version: %os_version% > os_version_log.txt

REM Display the OS version to the user
echo Detected OS Version:
echo %os_version%

REM Check if the OS version contains a specific string (e.g., Windows 10)
echo Verifying compatibility...
echo %os_version% | find "10.0" >nul
if %errorlevel%==0 (
    echo Compatible OS detected!
) else (
    echo Incompatible OS version. Script cannot proceed.
    exit /b
)

pause
```

### Explanation:
1. **Retrieve OS Version**: The `for` loop runs the `VER` command and stores its output in the `os_version` variable.
2. **Log the Output**: The version info is saved into a file named `os_version_log.txt`.
3. **Display to User**: The script prints the detected OS version.
4. **Compatibility Check**: The script checks if the OS version matches a specific string (e.g., "10.0" for Windows 10). Based on the result, it either proceeds or exits with an error message.

This example not only demonstrates how to use `VER` but also integrates it into a practical workflow. Let me know if you’d like further adjustments!


# Takeaways
* `VER` has no Arguments or Switches.
* The reason as to why the Command is important to use is to ensure a Batch Script's compatibility with the System that you are using it on.  Some Batch Commands may require Some Tools/Features that are only available on later versions of Windows.
* Due to the simplicity of the Command's Functionality, it will **NOT** provide the Edition (Home, Pro, Education, etc.) nor its Architecture (32 / 64 bit) in its Output.
