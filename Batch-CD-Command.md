The cd command in a Batch script is used to display or change the current directory. Here's how it works:

# Syntax
Without any Parameters, displays the Current Working Directory.  This will display the File Path before the Bracket `>`
```Batch
C:\Users\username> CD
```

# Change the Directory
To switch to another Directory, specify the path you want to move to
```Batch
C:\Users\username> CD C:\Users\<user>\Desktop
```

# Go to Parent Directory (One Level Up; Previous Folder)
Go to the parent directory, use two dots `..`
```Batch
C:\Users\username\Desktop> CD ..
```

# Go to Parent Directory (Two Levels Up; Previous Folder)
To go two levels up.  Use a Forward Slash `/`  
```Batch
C:\Users\username> CD ../..
```

# Access a Subdirectory
To enter a specific subdirectory, just provide its name.  You can also type in a letter or two and press the `Tab` Key on the Keyboard to autofill a Long Directory Name.
```Batch
C:\> CD Users
```

# Switching drives (Volumes)
Combine with the drive letter to switch between drives and directories
```Batch
C:\Users> CD P:\
```

When Switching Drives, you can view the Contents of its Directories, but you can't Switch to a Folder that is on a different Drive without the use of the `/d` Switch
```BATCH
P:\> CD /d E:\Projects
```

Also, if a Directory has Spaces in its Title, you must enclose either the Absolute or Relative File Path in Double Quotes `" "`
```BATCH
E:\Projects> CD "E:\Projects\Charts and Graphs"
```

You can also just use the Double Quotes regardless of if there are not any spaces.
```BATCH
E:\Projects> CD /d E:\Charts and Graphs
```

In Batch, when navigating Directories with the `CD` Command, Spaces and Case Sensitivity can behave differently depending on the Filesystem being used.

If you're on a Windows NTFS system, the Filesystem itself is case-insensitive by default, meaning it doesn't differentiate between Uppercase and Lowercase Letters. So, when you navigate to a Subdirectory, it doesn't require matching the case exactly but will interpret the path correctly regardless of capitalization. However, enclosing paths with spaces in quotes is still crucial for Batch to correctly parse the Command.
