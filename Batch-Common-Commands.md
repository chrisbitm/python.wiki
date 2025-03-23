# DIR Command
The `DIR` command in Batch is used to display a list of Files and Subdirectories in a specified directory. When you run it in the Command Prompt or within a Batch Script, it shows the Contents of the current Working Directory unless you specify a different path.

# Syntax
```Batch
DIR [drive:][path] [options]
```

# Header Information
* The Volume Label of The Drive.
* The Serial Number of the Volume.
* The Directory of Listing.
* The Date of Last Modification.
* The Time of Last Modification.
* `<DIR>` to clarify if the Specified Object is a Folder (Directory) or a File.
* The Name of the Directory / Folder.
* A total number Directories and Files.
* The Total number or Bytes that The Directory occupies versus how many Space you have free.

# Useful Options
## `/p`
Pauses Output when the Screen is full, allowing you to view one page at a time.
* The amount of Information that displays is determined by the Size of your Shell Window along with the Font Size of Text specified.  By default, this is 25 lines at a time.

```Batch
dir C:\Users\<user>\Documents /p
```

## `/w`
Displays Output in Wide format, showing as many entries as possible.
* The amount of Data shown is determined by the Size of the Shell Window along with the String Literal of the File Name(s).  Directories are wrapped inside Square Brackets `[ ]`
```Batch
dir C:\Documents /w
```

## `/a` (Attributes)
Displays files with specific Attributes (e.g., Hidden files, System Files, Files for Archive, et cetera).
```Batch
DIR C:\Documents /A:R
```

## `/o` (Sort Order)
Sorts Output based on certain criteria (e.g., by Name, Size, Date, etc.).
```Batch
DIR C:\Documents /O:-N
```
* This Example will give a list of every File and Directory Alphabetically in Descending Order (Z~A)


## `/s` 
Displays Files in the specified Directory and all Subdirectories.
* This will display all Header Information as the `Dir` command with no Switches.  Then it will list the Absolute Paths of the Directories including all Subdirectories with its Contents in each including all the Header Information included with the `DIR` command.  

## `/b`
Displays a bare format with no heading or Summary Information.
* This will display the Directories and File Names in one Single Column (No File Paths).

# Quirks
Below are Common Issues.  The discrepancies (Or Confusing) that you may find with the Command Prompt vs The Graphical User Interface (GUI). 
## Timestamps
The Timestamp corresponds to the last modification Date and Time of the File or Folder. This means it reflects the last time the File's Content was changed or edited.

It does not represent the Last Access Date (The last time the file was opened or read). To see the last access time, you'd typically need to use a different tool or command, or examining File Properties in a Graphical Interface (File Explorer).

### Format Differences
The Command Prompt the GUI (File Explorer) might display Timestamps in different formats. 
* The Command Prompt might only show the last modified timestamp, often rounded to the nearest second or minute.
* The GUI might show additional precision or reflect metadata changes that aren't captured by the `DIR` Command.

### Metadata Updates
When you view File Properties in the GUI, you're seeing information pulled directly from the file system, which might include more recent updates to Metadata. In contrast, the `DIR` command may show slightly outdated information cached by the shell or File System.

### Time Zone Adjustments
Sometimes the Timestamp in the GUI includes adjustments for Time Zone Settings or Daylight-Saving Time (DST), which could lead to small differences compared to what you see in Command Prompt.

## Size in Bytes
There can sometimes be slight differences in how the Size in Bytes is reflected between the Command Prompt and the GUI.

### File Allocation
The size displayed in the Command Prompt is the actual File Size in Bytes.

In the GUI, File Explorer often accounts for the allocated size on the disk (which depends on the File system and Cluster Size). This means a small file might show as larger in the GUI due to the minimum Cluster Size used for storage.

### Hidden Metadata
File Explorer may include hidden metadata or additional information in its size calculations (e.g., alternate data streams or disk compression).

### Disk Compression
If disk compression is enabled, the size shown in File Explorer might differ because it sometimes provides both the compressed size and the actual size on disk, while the Command Prompt only displays the actual size.

### Symbolic Links or Junctions
In cases involving symbolic links or directory junctions, the GUI and Command Prompt may display sizes differently because dir might treat the link as a separate entity, while the GUI could factor in the linked data.