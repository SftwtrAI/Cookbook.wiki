# Documentation for `prompt.bash`

## Overview

The `prompt.bash` script is a powerful utility designed to recursively find files within specified directories, filter them based on exclusion patterns, and concatenate their contents into a single output file. Each file's content in the final output is clearly demarcated by a header containing the original file's path.

This script is particularly useful for consolidating source code or other text-based files into a single context for tasks such as analysis, review, or as input for language models.

## How It Works

The script operates in a series of logical steps:

1.  **Initialization**: It begins by creating or clearing the specified output file to ensure a fresh start for each execution.
2.  **Building Exclusions**: The script dynamically constructs a set of arguments for the `find` command based on the `EXCLUDE_PATTERNS` array. Each pattern is translated into a `! -name "pattern"` argument, which tells the `find` command to ignore files matching that pattern.
3.  **File Discovery and Processing**: For each directory listed in the `FOLDERS` array, the script performs the following actions:
    *   It first verifies the existence of the directory. A warning is issued if a directory is not found, and the script moves on to the next one.
    *   The `find` command is used to search for all files (`-type f`) within the current directory. It applies the exclusion arguments built in the previous step.
    *   The output of `find` is piped to a `while` loop, which processes one file at a time. This method is robust and safely handles filenames that may contain spaces or special characters.
4.  **Content Aggregation**: For each file found:
    *   A header comment, such as `===== File: /path/to/your/file.js =====`, is appended to the output file.
    *   The entire content of the file is then appended to the output file.
    *   A blank line is added after each file's content to improve readability.
5.  **Completion**: Once all directories have been processed, a "Done" message is printed to the console, confirming that the contents have been merged into the output file.

## Configuration

All user-configurable options are located at the top of the script.

### `FOLDERS`

This is an array of strings, where each string is the absolute or relative path to a directory you want to include in the search.

**Example:**

```bash
FOLDERS=(
  "/path/to/project/src"
  "/path/to/project/components"
  # add more directories here...
)
```

### `EXCLUDE_PATTERNS`

This array holds a list of filename patterns to exclude from the final output. The patterns use standard "glob" syntax.

**Common Patterns:**

*   `*.log`: Excludes all files with the `.log` extension.
*   `node_modules`: Excludes the entire `node_modules` directory.
*   `*.png`, `*.ico`: Excludes common image formats.
*   `.git`, `.github`: Excludes Git-related directories.

**Example:**

```bash
EXCLUDE_PATTERNS=(
  "*.log"
  "secret.txt"
  "node_modules"
  # add other patterns here...
)
```

### `OUTPUT`

This variable defines the name of the file where all the collected text will be stored.

**Example:**

```bash
OUTPUT="output.txt"
```

## Usage

To use the script, follow these steps:

1.  **Save the script**: Save the code as `prompt.bash`.
2.  **Configure**: Edit the `FOLDERS`, `EXCLUDE_PATTERNS`, and `OUTPUT` variables within the script to match your project structure and needs.
3.  **Make it executable**: Open your terminal and run the following command to grant execute permissions to the script:
    ```sh
    chmod +x prompt.bash
    ```
4.  **Run the script**: Execute the script from your terminal:
    ```sh
    ./prompt.bash
    ```
5.  **Check the output**: Once the script finishes, a file named `output.txt` (or whatever you defined in the `OUTPUT` variable) will be available in the same directory, containing the concatenated content.