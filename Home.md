Welcome to the cache-Remover-Rust wiki!

# Cleaning Cache/Temp Files:

The program will attempt to list all files in the directory specified in the directory_path variable (C:\\Windows\\Temp in this case).
It will then check if each entry is a file and delete it if it is.
Deleted files will be logged, and any errors encountered during file deletion will be displayed in the terminal.

Feel free to customize the program's directory_path variable to specify the directory you want to clean. Remember to exercise caution when using this program, especially in system directories, as it will permanently delete files.