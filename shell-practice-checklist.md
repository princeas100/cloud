# 📚 COMPLETE BEGINNER SHELL SCRIPTING REFERENCE

## 1. SHELL SCRIPT BASICS

### Creating Your First Script
```bash
#!/bin/bash           # Shebang - tells system to use bash
# This is a comment

# Create script file
nano myscript.sh      # Or use vim, vi, any editor

# Basic script structure:
#!/bin/bash
echo "Hello, World!"

# Make executable
chmod +x myscript.sh

# Run script
./myscript.sh         # Execute from current directory
bash myscript.sh      # Alternative way
sh myscript.sh        # Using sh interpreter
```

### Script Template (Best Practice)
```bash
#!/bin/bash
#
# Script Name: example.sh
# Description: What this script does
# Author: Your Name
# Date: 2024-01-01
#

# Exit on error
set -e                # Exit if command fails
set -u                # Exit if undefined variable
set -o pipefail       # Exit if pipe fails

# Your code here
echo "Script started"

# More code...

echo "Script completed"
```

---

## 2. VARIABLES

### Declaring and Using Variables
```bash
# Creating variables (no spaces around =)
NAME="John"           # String variable
AGE=25                # Number variable
PI=3.14159            # Decimal number
TODAY=$(date)         # Command substitution
MYPATH=`pwd`          # Command substitution (old style)

# Using variables (with $ prefix)
echo $NAME            # Print variable
echo "Hello $NAME"    # Variable in string
echo "Hello ${NAME}"  # Recommended way (clearer)
echo 'Hello $NAME'    # Single quotes = literal (won't expand)

# Read-only variables (constants)
readonly DB_NAME="mydb"
declare -r API_KEY="secret123"

# Unsetting variables
unset NAME            # Remove variable
```

### Special Variables
```bash
$0                    # Script name
$1, $2, $3...         # Command line arguments
$#                    # Number of arguments
$@                    # All arguments as separate words
$*                    # All arguments as single word
$?                    # Exit status of last command
$$                    # Process ID of current script
$!                    # Process ID of last background command
$HOME                 # Home directory
$PATH                 # PATH variable
$USER                 # Current username
$HOSTNAME             # Computer name
$RANDOM               # Random number

# Example script using special variables:
#!/bin/bash
echo "Script name: $0"
echo "First argument: $1"
echo "Second argument: $2"
echo "Number of arguments: $#"
echo "All arguments: $@"
echo "Process ID: $$"

# Run: ./script.sh hello world
```

### Environment Variables
```bash
# View all environment variables
printenv              # All variables
env                   # All variables (alternative)
echo $PATH            # Specific variable

# Set environment variable
export VAR="value"    # Available to child processes
VAR="value"           # Only in current shell

# Add to PATH
export PATH=$PATH:/new/path

# Make permanent (add to ~/.bashrc)
echo 'export VAR="value"' >> ~/.bashrc
source ~/.bashrc      # Reload
```

---

## 3. USER INPUT

### Reading Input from User
```bash
# Basic input
read NAME             # Read input into NAME variable
echo "Hello $NAME"

# Input with prompt
read -p "Enter your name: " NAME
read -p "Enter your age: " AGE
echo "Hello $NAME, you are $AGE years old"

# Silent input (for passwords)
read -sp "Enter password: " PASSWORD
echo                  # New line after password
echo "Password saved"

# Read with default value
read -p "Enter name [John]: " NAME
NAME=${NAME:-John}    # Use John if empty
echo "Hello $NAME"

# Read multiple values
read -p "Enter first and last name: " FIRST LAST
echo "First: $FIRST, Last: $LAST"

# Read with timeout (in seconds)
read -t 5 -p "Enter name (5 sec timeout): " NAME

# Read single character
read -n 1 -p "Press any key to continue..."
echo

# Read from file
while IFS= read -r line; do
    echo "Line: $line"
done < file.txt
```

---

## 4. OUTPUT

### Printing Output
```bash
# Basic echo
echo "Hello World"
echo Hello World      # Quotes optional for simple text

# Echo with newline control
echo -n "No newline"  # Don't add newline at end
echo -e "Line1\nLine2"  # Enable escape sequences
echo -e "Tab\there"   # Tab character

# Printf (formatted output)
printf "Hello %s\n" "World"
printf "Number: %d\n" 42
printf "Float: %.2f\n" 3.14159
printf "%-10s %5d\n" "Name" 123  # Width formatting

# Redirect output
echo "text" > file.txt      # Overwrite file
echo "text" >> file.txt     # Append to file
echo "error" >&2            # Print to stderr

# Multiple outputs
echo "Info" | tee file.txt  # Print AND save to file
echo "Info" | tee -a file.txt  # Print AND append
```

---

## 5. CONDITIONAL STATEMENTS

### If-Else Statements
```bash
# Basic if
if [ condition ]; then
    echo "Condition is true"
fi

# If-else
if [ condition ]; then
    echo "True"
else
    echo "False"
fi

# If-elif-else
if [ condition1 ]; then
    echo "Condition 1 is true"
elif [ condition2 ]; then
    echo "Condition 2 is true"
else
    echo "All conditions false"
fi

# One-line if
[ condition ] && echo "True"
[ condition ] || echo "False"

# Example script
read -p "Enter a number: " NUM
if [ $NUM -gt 10 ]; then
    echo "Greater than 10"
elif [ $NUM -eq 10 ]; then
    echo "Equal to 10"
else
    echo "Less than 10"
fi
```

### Test Operators - Numbers
```bash
[ $a -eq $b ]         # Equal to
[ $a -ne $b ]         # Not equal to
[ $a -gt $b ]         # Greater than
[ $a -ge $b ]         # Greater than or equal
[ $a -lt $b ]         # Less than
[ $a -le $b ]         # Less than or equal

# Example
NUM=5
if [ $NUM -gt 3 ]; then
    echo "Number is greater than 3"
fi
```

### Test Operators - Strings
```bash
[ -z "$str" ]         # String is empty (zero length)
[ -n "$str" ]         # String is not empty
[ "$a" = "$b" ]       # Strings are equal
[ "$a" != "$b" ]      # Strings are not equal
[ "$a" < "$b" ]       # String a comes before b (alphabetically)
[ "$a" > "$b" ]       # String a comes after b

# Example
read -p "Enter your name: " NAME
if [ -z "$NAME" ]; then
    echo "Name cannot be empty"
else
    echo "Hello $NAME"
fi
```

### Test Operators - Files
```bash
[ -e file ]           # File exists
[ -f file ]           # File exists and is regular file
[ -d directory ]      # Directory exists
[ -r file ]           # File is readable
[ -w file ]           # File is writable
[ -x file ]           # File is executable
[ -s file ]           # File exists and not empty
[ -L file ]           # File is symbolic link
[ file1 -nt file2 ]   # File1 is newer than file2
[ file1 -ot file2 ]   # File1 is older than file2

# Example
if [ -f "/etc/passwd" ]; then
    echo "File exists"
else
    echo "File does not exist"
fi

# Check before reading file
if [ -r "data.txt" ]; then
    cat data.txt
else
    echo "Cannot read file"
fi
```

### Logical Operators
```bash
# AND operator
if [ condition1 ] && [ condition2 ]; then
    echo "Both true"
fi

if [ condition1 -a condition2 ]; then
    echo "Both true"
fi

# OR operator
if [ condition1 ] || [ condition2 ]; then
    echo "At least one is true"
fi

if [ condition1 -o condition2 ]; then
    echo "At least one is true"
fi

# NOT operator
if [ ! condition ]; then
    echo "Condition is false"
fi

# Example
AGE=25
if [ $AGE -ge 18 ] && [ $AGE -le 65 ]; then
    echo "Working age"
fi
```

### Modern Test Syntax [[ ]]
```bash
# Double brackets - more powerful, fewer quotes needed
[[ $var == "value" ]]     # String comparison
[[ $var == val* ]]        # Pattern matching
[[ $var =~ ^[0-9]+$ ]]    # Regex matching
[[ $a > $b ]]             # Lexicographic comparison

# Example
read -p "Enter email: " EMAIL
if [[ $EMAIL =~ ^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$ ]]; then
    echo "Valid email"
else
    echo "Invalid email"
fi
```

---

## 6. CASE STATEMENTS

### Switch-Case Structure
```bash
# Basic case statement
case $variable in
    pattern1)
        echo "Matched pattern 1"
        ;;
    pattern2)
        echo "Matched pattern 2"
        ;;
    pattern3|pattern4)
        echo "Matched pattern 3 or 4"
        ;;
    *)
        echo "No match (default)"
        ;;
esac

# Menu example
echo "Select an option:"
echo "1. Start"
echo "2. Stop"
echo "3. Restart"
read -p "Enter choice [1-3]: " CHOICE

case $CHOICE in
    1)
        echo "Starting service..."
        ;;
    2)
        echo "Stopping service..."
        ;;
    3)
        echo "Restarting service..."
        ;;
    *)
        echo "Invalid choice"
        ;;
esac

# Pattern matching
case $FILENAME in
    *.txt)
        echo "Text file"
        ;;
    *.jpg|*.png|*.gif)
        echo "Image file"
        ;;
    *.sh)
        echo "Shell script"
        ;;
    *)
        echo "Unknown file type"
        ;;
esac
```

---

## 7. LOOPS

### For Loops
```bash
# Loop through range
for i in {1..5}; do
    echo "Number: $i"
done

for i in {1..10..2}; do    # Step by 2
    echo $i                 # Prints 1, 3, 5, 7, 9
done

# Loop through list
for item in apple banana orange; do
    echo "Fruit: $item"
done

# Loop through files
for file in *.txt; do
    echo "Processing $file"
    # Do something with file
done

# Loop through command output
for user in $(cat users.txt); do
    echo "User: $user"
done

# C-style for loop
for ((i=0; i<10; i++)); do
    echo "Counter: $i"
done

# Loop with array
FRUITS=("apple" "banana" "orange")
for fruit in "${FRUITS[@]}"; do
    echo $fruit
done

# Practical example: Backup files
for file in *.conf; do
    cp "$file" "$file.backup"
    echo "Backed up: $file"
done
```

### While Loops
```bash
# Basic while loop
counter=0
while [ $counter -lt 5 ]; do
    echo "Counter: $counter"
    ((counter++))
done

# Read file line by line
while IFS= read -r line; do
    echo "Line: $line"
done < file.txt

# Infinite loop
while true; do
    echo "Running..."
    sleep 1
done

# Menu loop
while true; do
    echo "Menu:"
    echo "1. Option 1"
    echo "2. Option 2"
    echo "3. Exit"
    read -p "Choice: " choice

    case $choice in
        1) echo "You selected 1" ;;
        2) echo "You selected 2" ;;
        3) echo "Goodbye!"; break ;;
        *) echo "Invalid choice" ;;
    esac
done

# Wait for condition
while [ ! -f /tmp/done.txt ]; do
    echo "Waiting for file..."
    sleep 2
done
echo "File found!"
```

### Until Loops
```bash
# Runs until condition becomes true
counter=0
until [ $counter -ge 5 ]; do
    echo "Counter: $counter"
    ((counter++))
done

# Wait until file exists
until [ -f /tmp/ready ]; do
    echo "Waiting..."
    sleep 1
done

# Wait for service
until ping -c 1 google.com &> /dev/null; do
    echo "Waiting for network..."
    sleep 2
done
echo "Network is up!"
```

### Loop Control
```bash
# Break - exit loop
for i in {1..10}; do
    if [ $i -eq 5 ]; then
        break    # Exit loop when i=5
    fi
    echo $i
done

# Continue - skip iteration
for i in {1..10}; do
    if [ $i -eq 5 ]; then
        continue    # Skip when i=5
    fi
    echo $i
done

# Nested loops with break
for i in {1..3}; do
    for j in {1..3}; do
        if [ $j -eq 2 ]; then
            break    # Breaks inner loop only
        fi
        echo "$i - $j"
    done
done
```

---

## 8. FUNCTIONS

### Defining and Calling Functions
```bash
# Basic function
greet() {
    echo "Hello, World!"
}

# Call function
greet

# Function with parameters
greet_user() {
    echo "Hello, $1!"    # $1 is first parameter
}

greet_user "John"        # Prints: Hello, John!

# Multiple parameters
full_name() {
    echo "Full name: $1 $2"
}

full_name "John" "Doe"   # Prints: Full name: John Doe

# Function with local variables
calculate() {
    local num1=$1        # Local variable
    local num2=$2
    local result=$((num1 + num2))
    echo $result
}

result=$(calculate 5 3)
echo "Result: $result"   # Prints: Result: 8
```

### Function Return Values
```bash
# Return exit status (0-255)
is_even() {
    if [ $(($1 % 2)) -eq 0 ]; then
        return 0    # Success (true)
    else
        return 1    # Failure (false)
    fi
}

# Use function
if is_even 4; then
    echo "Number is even"
else
    echo "Number is odd"
fi

# Return string via echo
get_timestamp() {
    echo $(date +%Y-%m-%d_%H-%M-%S)
}

timestamp=$(get_timestamp)
echo "Timestamp: $timestamp"

# Return multiple values (via echo)
get_user_info() {
    echo "John 25 Engineer"
}

read name age job <<< $(get_user_info)
echo "Name: $name, Age: $age, Job: $job"
```

### Function Examples
```bash
# Check if file exists
file_exists() {
    if [ -f "$1" ]; then
        echo "File $1 exists"
        return 0
    else
        echo "File $1 does not exist"
        return 1
    fi
}

# Create backup
backup_file() {
    if [ -f "$1" ]; then
        cp "$1" "$1.backup.$(date +%Y%m%d)"
        echo "Backup created"
    else
        echo "File not found"
        return 1
    fi
}

# Calculate sum
sum() {
    local total=0
    for num in "$@"; do    # Loop through all arguments
        ((total += num))
    done
    echo $total
}

result=$(sum 1 2 3 4 5)
echo "Sum: $result"        # Prints: Sum: 15

# Print separator
separator() {
    printf '=%.0s' {1..50}
    echo
}

# Usage
separator
echo "Some content"
separator
```

---

## 9. ARRAYS

### Creating and Using Arrays
```bash
# Declare array
fruits=("apple" "banana" "orange")
numbers=(1 2 3 4 5)
empty_array=()

# Another way to declare
declare -a colors
colors=("red" "green" "blue")

# Access elements (0-indexed)
echo ${fruits[0]}        # First element: apple
echo ${fruits[1]}        # Second element: banana
echo ${fruits[2]}        # Third element: orange
echo ${fruits[-1]}       # Last element: orange

# Get all elements
echo ${fruits[@]}        # All elements (space separated)
echo ${fruits[*]}        # All elements (alternative)

# Array length
echo ${#fruits[@]}       # Number of elements: 3

# Add elements
fruits+=("grape")        # Append to end
fruits[10]="mango"       # Set specific index

# Change element
fruits[0]="pear"         # Change first element

# Slice array (from index 1, take 2 elements)
echo ${fruits[@]:1:2}
```

### Looping Through Arrays
```bash
# Method 1: For loop
fruits=("apple" "banana" "orange")
for fruit in "${fruits[@]}"; do
    echo "Fruit: $fruit"
done

# Method 2: Index-based loop
for i in "${!fruits[@]}"; do
    echo "Index $i: ${fruits[$i]}"
done

# Method 3: C-style loop
for ((i=0; i<${#fruits[@]}; i++)); do
    echo "${fruits[$i]}"
done
```

### Associative Arrays (Hash/Dictionary)
```bash
# Declare associative array
declare -A person

# Add key-value pairs
person[name]="John"
person[age]=30
person[city]="New York"

# Access values
echo ${person[name]}     # John
echo ${person[age]}      # 30

# Get all keys
echo ${!person[@]}       # name age city

# Get all values
echo ${person[@]}        # John 30 New York

# Loop through associative array
for key in "${!person[@]}"; do
    echo "$key: ${person[$key]}"
done

# Check if key exists
if [ -v person[name] ]; then
    echo "Name exists"
fi

# Example: Count word frequency
declare -A word_count
text="hello world hello bash world"
for word in $text; do
    ((word_count[$word]++))
done

for word in "${!word_count[@]}"; do
    echo "$word: ${word_count[$word]}"
done
```

---

## 10. STRING OPERATIONS

### String Manipulation
```bash
# String length
str="Hello World"
echo ${#str}             # 11

# Substring (from position, length)
echo ${str:0:5}          # Hello
echo ${str:6}            # World (from position 6 to end)
echo ${str:6:5}          # World (from position 6, length 5)
echo ${str: -5}          # World (last 5 characters, note space)

# String concatenation
first="Hello"
last="World"
full="$first $last"      # Hello World
full="${first}${last}"   # HelloWorld

# Convert case
str="Hello World"
echo ${str^^}            # HELLO WORLD (uppercase)
echo ${str,,}            # hello world (lowercase)
echo ${str^}             # Hello world (capitalize first)
```

### String Replacement
```bash
str="Hello World World"

# Replace first occurrence
echo ${str/World/Universe}     # Hello Universe World

# Replace all occurrences
echo ${str//World/Universe}    # Hello Universe Universe

# Remove from beginning
echo ${str#Hello }             # World World

# Remove from end
echo ${str% World}             # Hello World

# Remove shortest match from beginning
file="backup.tar.gz"
echo ${file#*.}                # tar.gz

# Remove longest match from beginning
echo ${file##*.}               # gz

# Remove shortest match from end
echo ${file%.*}                # backup.tar

# Remove longest match from end
echo ${file%%.*}               # backup
```

### String Comparison
```bash
str1="hello"
str2="world"

# Equality
if [ "$str1" = "$str2" ]; then
    echo "Equal"
else
    echo "Not equal"
fi

# Empty check
if [ -z "$str1" ]; then
    echo "String is empty"
fi

if [ -n "$str1" ]; then
    echo "String is not empty"
fi

# Contains substring
if [[ "$str1" == *"ell"* ]]; then
    echo "Contains 'ell'"
fi

# Starts with
if [[ "$str1" == "hel"* ]]; then
    echo "Starts with 'hel'"
fi

# Ends with
if [[ "$str1" == *"lo" ]]; then
    echo "Ends with 'lo'"
fi
```

---

## 11. ARITHMETIC OPERATIONS

### Basic Arithmetic
```bash
# Using $(( ))
a=5
b=3

echo $((a + b))          # Addition: 8
echo $((a - b))          # Subtraction: 2
echo $((a * b))          # Multiplication: 15
echo $((a / b))          # Division: 1 (integer division)
echo $((a % b))          # Modulus: 2
echo $((a ** b))         # Power: 125

# Increment/Decrement
((a++))                  # Increment
((a--))                  # Decrement
((a += 5))               # Add 5 to a
((a -= 3))               # Subtract 3 from a
((a *= 2))               # Multiply a by 2

# Using let
let result=5+3
echo $result             # 8

let "result = 5 * 3"
echo $result             # 15

# Using expr (old method)
result=$(expr 5 + 3)     # Note spaces
echo $result             # 8
```

### Floating Point Arithmetic
```bash
# Bash doesn't support floating point natively
# Use bc calculator

# Basic bc usage
echo "5.5 + 3.2" | bc    # 8.7
echo "10 / 3" | bc       # 3 (integer)
echo "scale=2; 10 / 3" | bc  # 3.33 (2 decimal places)

# Using bc in scripts
result=$(echo "scale=2; 5.5 * 3.2" | bc)
echo $result             # 17.60

# Complex calculations
result=$(bc <<< "scale=2; (5 + 3) * 2 / 4")
echo $result

# Using awk for floating point
result=$(awk "BEGIN {print 5.5 + 3.2}")
echo $result             # 8.7
```

### Comparison Operators
```bash
a=10
b=20

# Numeric comparison in if statements
if [ $a -eq $b ]; then echo "Equal"; fi
if [ $a -ne $b ]; then echo "Not equal"; fi
if [ $a -gt $b ]; then echo "Greater"; fi
if [ $a -ge $b ]; then echo "Greater or equal"; fi
if [ $a -lt $b ]; then echo "Less"; fi
if [ $a -le $b ]; then echo "Less or equal"; fi

# Using (( )) for arithmetic conditions
if (( a < b )); then echo "a is less than b"; fi
if (( a == 10 )); then echo "a equals 10"; fi
if (( a > 5 && b < 30 )); then echo "Both true"; fi
```

---

## 12. FILE OPERATIONS IN SCRIPTS

### Reading Files
```bash
# Read entire file
content=$(cat file.txt)
echo "$content"

# Read file line by line
while IFS= read -r line; do
    echo "Line: $line"
done < file.txt

# Read with line numbers
line_num=1
while IFS= read -r line; do
    echo "$line_num: $line"
    ((line_num++))
done < file.txt

# Read specific lines
sed -n '5p' file.txt     # Read line 5
sed -n '5,10p' file.txt  # Read lines 5-10
head -n 5 file.txt       # First 5 lines
tail -n 5 file.txt       # Last 5 lines

# Check if file exists before reading
if [ -f "file.txt" ]; then
    cat file.txt
else
    echo "File not found"
fi
```

### Writing Files
```bash
# Overwrite file
echo "Hello" > file.txt

# Append to file
echo "World" >> file.txt

# Write multiple lines
cat > file.txt <<EOF
Line 1
Line 2
Line 3
EOF

# Write array to file
arr=("line1" "line2" "line3")
printf "%s\n" "${arr[@]}" > file.txt

# Write with formatting
printf "Name: %s\nAge: %d\n" "John" 25 > file.txt

# Copy file
cp source.txt dest.txt

# Create backup before writing
if [ -f "config.txt" ]; then
    cp config.txt config.txt.backup
fi
echo "new config" > config.txt
```

### File Processing Examples
```bash
# Count lines, words, characters
wc -l file.txt           # Count lines
wc -w file.txt           # Count words
wc -c file.txt           # Count characters

# Search and replace in file
sed -i 's/old/new/g' file.txt    # In-place replacement

# Filter lines
grep "pattern" file.txt          # Lines matching pattern
grep -v "pattern" file.txt       # Lines NOT matching
awk '/pattern/' file.txt         # Lines matching pattern

# Extract columns
awk '{print $1}' file.txt        # First column
cut -d',' -f1 file.csv           # First field (CSV)

# Sort and unique
sort file.txt                    # Sort lines
sort -u file.txt                 # Sort and remove duplicates
uniq file.txt                    # Remove adjacent duplicates

# Practical example: Process CSV
while IFS=',' read -r name age city; do
    echo "Name: $name, Age: $age, City: $city"
done < data.csv
```

---

## 13. COMMAND LINE ARGUMENTS

### Handling Arguments
```bash
#!/bin/bash

# Script arguments
echo "Script name: $0"
echo "First argument: $1"
echo "Second argument: $2"
echo "All arguments: $@"
echo "Number of arguments: $#"

# Check if arguments provided
if [ $# -eq 0 ]; then
    echo "No arguments provided"
    echo "Usage: $0 <arg1> <arg2>"
    exit 1
fi

# Loop through arguments
for arg in "$@"; do
    echo "Argument: $arg"
done

# Example: File operations script
if [ $# -lt 2 ]; then
    echo "Usage: $0 <source> <destination>"
    exit 1
fi

SOURCE=$1
DEST=$2
cp "$SOURCE" "$DEST"
echo "Copied $SOURCE to $DEST"
```

### Using getopts (Option Parsing)
```bash
#!/bin/bash

# Parse command line options
while getopts "f:v:h" opt; do
    case $opt in
        f)
            FILE=$OPTARG
            echo "File: $FILE"
            ;;
        v)
            VERBOSE=$OPTARG
            echo "Verbose: $VERBOSE"
            ;;
        h)
            echo "Usage: $0 [-f file] [-v verbose] [-h help]"
            exit 0
            ;;
        \?)
            echo "Invalid option: -$OPTARG"
            exit 1
            ;;
    esac
done

# Shift to get remaining arguments
shift $((OPTIND-1))

# Example usage: ./script.sh -f myfile.txt -v true
```

---

## 14. ERROR HANDLING & DEBUGGING

### Exit Status
```bash
# Check if command succeeded
if command; then
    echo "Success"
else
    echo "Failed"
fi

# Using $?
command
if [ $? -eq 0 ]; then
    echo "Success"
else
    echo "Failed"
fi

# Exit with status
exit 0               # Success
exit 1               # Generic error
exit 2               # Misuse of command

# Custom error function
error_exit() {
    echo "ERROR: $1" >&2
    exit 1
}

# Usage
[ -f file.txt ] || error_exit "File not found"
```

### Script Safety Options
```bash
#!/bin/bash

# Exit on error
set -e               # Exit if any command fails

# Exit on undefined variable
set -u               # Exit if undefined variable used

# Pipe failure
set -o pipefail      # Exit if any pipe command fails

# Combine all
set -euo pipefail

# Example
set -e
command1
command2             # If fails, script exits
command3             # Won't run if command2 fails

# Temporarily disable exit on error
set +e
command_that_might_fail
set -e
```

### Debugging
```bash
# Debug mode (print commands before executing)
set -x               # Enable debug mode
set +x               # Disable debug mode

# Run script in debug mode
bash -x script.sh

# Debug specific section
set -x
command1
command2
set +x

# Custom debug messages
DEBUG=true
debug_msg() {
    if [ "$DEBUG" = true ]; then
        echo "DEBUG: $1" >&2
    fi
}

debug_msg "Starting process"
debug_msg "Variable value: $VAR"

# Verbose mode
VERBOSE=false

verbose_msg() {
    if [ "$VERBOSE" = true ]; then
        echo "$1"
    fi
}
```

### Try-Catch Pattern
```bash
#!/bin/bash

# Trap errors
trap 'echo "Error on line $LINENO"' ERR

# Trap exit
trap 'echo "Script exiting"' EXIT

# Trap interrupts (Ctrl+C)
trap 'echo "Interrupted"; exit 1' INT TERM

# Cleanup on exit
cleanup() {
    echo "Cleaning up..."
    rm -f /tmp/tempfile
}

trap cleanup EXIT

# Example
#!/bin/bash
set -e
trap 'echo "Error: Command failed"; exit 1' ERR

command1
command2
command3
```

---

## 15. PRACTICAL SCRIPT EXAMPLES

### Example 1: System Information Script
```bash
#!/bin/bash

echo "====== System Information ======"
echo "Hostname: $(hostname)"
echo "OS: $(uname -s)"
echo "Kernel: $(uname -r)"
echo "Uptime: $(uptime -p)"
echo ""
echo "====== CPU Info ======"
echo "CPU: $(lscpu | grep 'Model name' | cut -d':' -f2 | xargs)"
echo "Cores: $(nproc)"
echo ""
echo "====== Memory Info ======"
free -h
echo ""
echo "====== Disk Usage ======"
df -h /
```

### Example 2: Backup Script
```bash
#!/bin/bash

# Configuration
SOURCE="/home/user/documents"
BACKUP_DIR="/backup"
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="backup_$DATE.tar.gz"

# Create backup directory
mkdir -p "$BACKUP_DIR"

# Create backup
echo "Creating backup..."
tar -czf "$BACKUP_DIR/$BACKUP_FILE" "$SOURCE" 2>/dev/null

if [ $? -eq 0 ]; then
    echo "Backup created: $BACKUP_FILE"
    echo "Size: $(du -h "$BACKUP_DIR/$BACKUP_FILE" | cut -f1)"
else
    echo "Backup failed!"
    exit 1
fi

# Keep only last 7 backups
echo "Cleaning old backups..."
cd "$BACKUP_DIR"
ls -t backup_*.tar.gz | tail -n +8 | xargs -r rm
echo "Backup complete!"
```

### Example 3: User Menu Script
```bash
#!/bin/bash

show_menu() {
    clear
    echo "===== Main Menu ====="
    echo "1. Show Date"
    echo "2. Show Users"
    echo "3. Show Disk Usage"
    echo "4. Exit"
    echo "===================="
}

while true; do
    show_menu
    read -p "Enter choice [1-4]: " choice

    case $choice in
        1)
            echo "Current date: $(date)"
            ;;
        2)
            echo "Logged in users:"
            who
            ;;
        3)
            echo "Disk usage:"
            df -h
            ;;
        4)
            echo "Goodbye!"
            exit 0
            ;;
        *)
            echo "Invalid choice"
            ;;
    esac

    read -p "Press Enter to continue..."
done
```

### Example 4: File Organizer Script
```bash
#!/bin/bash

# Organize files by extension
SCAN_DIR="${1:-.}"  # Use provided dir or current dir

echo "Organizing files in: $SCAN_DIR"

# Create directories
mkdir -p "$SCAN_DIR"/{Images,Documents,Videos,Archives,Others}

# Move files
for file in "$SCAN_DIR"/*; do
    [ -f "$file" ] || continue  # Skip if not a file

    case "${file,,}" in  # Convert to lowercase
        *.jpg|*.png|*.gif|*.jpeg)
            mv "$file" "$SCAN_DIR/Images/"
            ;;
        *.pdf|*.doc|*.docx|*.txt)
            mv "$file" "$SCAN_DIR/Documents/"
            ;;
        *.mp4|*.avi|*.mkv)
            mv "$file" "$SCAN_DIR/Videos/"
            ;;
        *.zip|*.tar|*.gz|*.tar.gz)
            mv "$file" "$SCAN_DIR/Archives/"
            ;;
        *)
            mv "$file" "$SCAN_DIR/Others/"
            ;;
    esac
done

echo "Organization complete!"
```

### Example 5: Log Monitor Script
```bash
#!/bin/bash

LOG_FILE="${1:-/var/log/syslog}"
KEYWORD="${2:-error}"

if [ ! -f "$LOG_FILE" ]; then
    echo "Log file not found: $LOG_FILE"
    exit 1
fi

echo "Monitoring $LOG_FILE for '$KEYWORD'..."
echo "Press Ctrl+C to stop"
echo ""

tail -f "$LOG_FILE" | grep --line-buffered -i "$KEYWORD" | while read line; do
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $line"
done
```

### Example 6: Automated Testing Script
```bash
#!/bin/bash

# Simple test framework
TESTS_PASSED=0
TESTS_FAILED=0

test_assert() {
    if [ "$1" = "$2" ]; then
        echo "✓ PASS: $3"
        ((TESTS_PASSED++))
    else
        echo "✗ FAIL: $3"
        echo "  Expected: $2"
        echo "  Got: $1"
        ((TESTS_FAILED++))
    fi
}

# Run tests
echo "Running tests..."
echo ""

test_assert "$(expr 2 + 2)" "4" "Addition test"
test_assert "$(expr 5 - 3)" "2" "Subtraction test"
test_assert "$(expr 3 \* 4)" "12" "Multiplication test"

echo ""
echo "Tests passed: $TESTS_PASSED"
echo "Tests failed: $TESTS_FAILED"

[ $TESTS_FAILED -eq 0 ] && exit 0 || exit 1
```

---

## 16. REGULAR EXPRESSIONS IN BASH

### Pattern Matching
```bash
# Using =~ operator in [[]]
string="hello123world"

# Check if contains numbers
if [[ $string =~ [0-9] ]]; then
    echo "Contains numbers"
fi

# Extract numbers
if [[ $string =~ ([0-9]+) ]]; then
    echo "Numbers found: ${BASH_REMATCH[1]}"
fi

# Email validation
email="user@example.com"
if [[ $email =~ ^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$ ]]; then
    echo "Valid email"
fi

# IP address validation
ip="192.168.1.1"
if [[ $ip =~ ^[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}$ ]]; then
    echo "Valid IP format"
fi

# URL validation
url="https://example.com"
if [[ $url =~ ^https?://[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}(/.*)?$ ]]; then
    echo "Valid URL"
fi
```

### Using grep with Regex
```bash
# Basic patterns
grep "pattern" file.txt
grep "^start" file.txt       # Lines starting with "start"
grep "end$" file.txt         # Lines ending with "end"
grep "[0-9]" file.txt        # Lines with numbers

# Extended regex (-E)
grep -E "word1|word2" file.txt    # OR operator
grep -E "[0-9]{3}-[0-9]{4}" file.txt  # Phone: 123-4567
grep -E "^(start|begin)" file.txt     # Lines starting with start or begin
```

---

## 17. ADVANCED TOPICS

### Process Substitution
```bash
# Compare output of two commands
diff <(ls dir1) <(ls dir2)

# Use command output as file
while read line; do
    echo "Line: $line"
done < <(command)

# Multiple inputs
paste <(seq 1 5) <(seq 6 10)
```

### Here Documents & Here Strings
```bash
# Here document
cat <<EOF
This is a multi-line
text that can contain
variables: $USER
EOF

# Here document (no variable expansion)
cat <<'EOF'
This will print $USER literally
EOF

# Write to file
cat > file.txt <<EOF
Line 1
Line 2
EOF

# Here string
read var <<< "hello world"
echo $var

# Use with grep
grep "pattern" <<< "$string"
```

### Command Substitution
```bash
# Using $()
current_date=$(date)
file_count=$(ls | wc -l)

# Using backticks (old style)
current_date=`date`

# Nested command substitution
result=$(echo "Today is $(date +%A)")
```

### Subshells
```bash
# Run in subshell (doesn't affect parent)
(cd /tmp && pwd)
pwd                  # Still in original directory

# Variables in subshell
VAR="parent"
(VAR="child"; echo $VAR)  # Prints: child
echo $VAR                  # Prints: parent

# Background processes
(sleep 5 && echo "Done") &
```

---

## 18. BEST PRACTICES

### Script Template
```bash
#!/bin/bash
#
# Script: script-name.sh
# Description: What this script does
# Author: Your Name
# Date: 2024-01-01
#

# Strict mode
set -euo pipefail

# Configuration
readonly SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
readonly SCRIPT_NAME="$(basename "$0")"

# Colors for output
readonly RED='\033[0;31m'
readonly GREEN='\033[0;32m'
readonly YELLOW='\033[1;33m'
readonly NC='\033[0m' # No Color

# Functions
log_info() {
    echo -e "${GREEN}[INFO]${NC} $1"
}

log_error() {
    echo -e "${RED}[ERROR]${NC} $1" >&2
}

log_warn() {
    echo -e "${YELLOW}[WARN]${NC} $1"
}

usage() {
    cat <<EOF
Usage: $SCRIPT_NAME [OPTIONS]

Description of script

Options:
    -h, --help      Show this help message
    -v, --verbose   Verbose output
EOF
}

# Main function
main() {
    log_info "Starting script"

    # Your code here

    log_info "Script completed"
}

# Run main
main "$@"
```

### Coding Standards
```bash
# Use meaningful variable names
USER_COUNT=10              # Good
x=10                       # Bad

# Use uppercase for constants
readonly MAX_RETRIES=3
readonly CONFIG_FILE="/etc/app.conf"

# Use lowercase for local variables
local temp_file="/tmp/data.txt"

# Always quote variables
echo "$var"                # Good
echo $var                  # Bad (can cause issues)

# Use [[]] instead of []
if [[ $var = "value" ]]; then    # Good
if [ $var = "value" ]; then      # OK but less powerful

# Check command success
if command; then           # Good
if [ $? -eq 0 ]; then     # OK but verbose

# Use functions
calculate_sum() {          # Good
    local sum=0
    for num in "$@"; do
        ((sum += num))
    done
    echo $sum
}

# Add comments
# This function calculates total
calculate_total() {
    # Implementation
}
```

---

## 19. USEFUL ONE-LINERS

### File Operations
```bash
# Find and delete files older than 30 days
find /path -type f -mtime +30 -delete

# Find and replace in multiple files
find . -name "*.txt" -exec sed -i 's/old/new/g' {} \;

# Copy only newer files
rsync -av --update source/ dest/

# Create directory and cd into it
mkdir -p dir && cd $_

# Batch rename files
for f in *.txt; do mv "$f" "${f%.txt}.bak"; done
```

### Text Processing
```bash
# Remove duplicate lines (keep order)
awk '!seen[$0]++' file.txt

# Print specific columns
awk '{print $1, $3}' file.txt

# Sum column values
awk '{sum+=$1} END {print sum}' file.txt

# Replace multiple spaces with single
sed 's/  */ /g' file.txt

# Remove empty lines
sed '/^$/d' file.txt

# Number lines
nl file.txt
```

### System Operations
```bash
# Find processes by name
ps aux | grep process_name

# Kill all processes by name
pkill -9 process_name

# Find large files
find / -type f -size +100M 2>/dev/null

# Show directory sizes
du -sh */ | sort -h

# Monitor file changes
watch -n 1 'ls -l file.txt'

# Check port usage
lsof -i :8080
```

---

## 20. DEBUGGING TIPS

### Common Mistakes
```bash
# Wrong: Missing quotes
if [ $var = "value" ]      # Fails if var is empty
if [ "$var" = "value" ]    # Correct

# Wrong: Missing spaces
if [$var = "value"]        # Error
if [ $var = "value" ]      # Correct

# Wrong: Using = for numbers
if [ $num = 5 ]            # Works but not semantic
if [ $num -eq 5 ]          # Correct

# Wrong: Not checking file exists
cat file.txt               # May fail
[ -f file.txt ] && cat file.txt  # Safe

# Wrong: Unquoted variables with spaces
file="my file.txt"
cat $file                  # Fails
cat "$file"                # Correct
```

### Debug Techniques
```bash
# Print variable values
echo "Debug: var=$var"

# Print to stderr
echo "Error message" >&2

# Exit with error
[ condition ] || { echo "Error"; exit 1; }

# Verbose mode
VERBOSE=1
[ "$VERBOSE" = 1 ] && echo "Debug info"

# Use trap
trap 'echo "Line $LINENO: Command failed"' ERR
```

---

## 🎓 PRACTICE EXERCISES

### Beginner Level
```bash
# 1. Hello World
# Write a script that prints "Hello, World!"

# 2. User Greeting
# Ask user for name and greet them

# 3. Number Calculator
# Take two numbers and print sum, diff, product, division

# 4. Even or Odd
# Check if a number is even or odd

# 5. File Checker
# Check if a file exists and print its size
```

### Intermediate Level
```bash
# 6. File Backup
# Create backup of files with timestamp

# 7. Log Analyzer
# Count specific words in log file

# 8. Directory Organizer
# Organize files by extension

# 9. System Monitor
# Display CPU, memory, disk usage

# 10. Menu System
# Create interactive menu with options
```

### Advanced Level
```bash
# 11. Automated Backup System
# Full backup system with rotation

# 12. Service Monitor
# Monitor services and restart if down

# 13. Database Backup
# Backup database with error handling

# 14. Deployment Script
# Deploy application with pre/post checks

# 15. Test Framework
# Create simple testing framework
```

---

## 💡 TIPS FOR BEGINNERS

1. **Start Simple** - Begin with basic scripts and gradually add features
2. **Test Frequently** - Test each section before moving forward
3. **Use Comments** - Comment your code to remember what it does
4. **Check Syntax** - Use `bash -n script.sh` to check syntax
5. **Use ShellCheck** - Install and use `shellcheck` for best practices
6. **Read Error Messages** - They usually tell you exactly what's wrong
7. **Use `set -x`** - Debug by seeing what's being executed
8. **One Thing at a Time** - Master basics before advanced topics
9. **Keep Scripts Modular** - Use functions for reusability
10. **Practice Daily** - Write small scripts regularly

---

## 📚 LEARNING PATH

### Week 1: Fundamentals
- Variables and output
- User input
- Basic conditionals
- Simple loops

### Week 2: Intermediate
- Functions
- Arrays
- String manipulation
- File operations

### Week 3: Advanced
- Error handling
- Command line arguments
- Regular expressions
- Advanced loops

### Week 4: Real Projects
- Backup scripts
- System monitoring
- Log analysis
- Automation tasks

---

## 🔧 USEFUL RESOURCES

### Quick Reference
```bash
# Check bash version
bash --version

# Manual pages
man bash

# Help for builtins
help [command]

# Syntax check (don't execute)
bash -n script.sh

# Debug mode
bash -x script.sh

# Check script with ShellCheck
shellcheck script.sh
```

---

**You're now ready to start shell scripting! Practice is key - write scripts daily and you'll master it quickly!**

**Remember: Every expert was once a beginner. Start coding!** 🚀
