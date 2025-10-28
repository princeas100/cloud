# 📚 COMPLETE BEGINNER LINUX COMMAND REFERENCE

## 1. NAVIGATION & FILE SYSTEM

### Basic Navigation
```bash
pwd                    # Print Working Directory - shows where you are
cd /path/to/dir       # Change Directory to absolute path
cd ~                  # Go to home directory
cd ..                 # Go up one directory
cd ../..              # Go up two directories
cd -                  # Go to previous directory
ls                    # List files and directories
ls -l                 # List in long format (detailed)
ls -a                 # List all files (including hidden)
ls -lh                # List with human-readable file sizes
ls -lt                # List sorted by modification time
ls -lR                # List recursively (show subdirectories)
tree                  # Show directory structure as tree (need to install)
```

### Understanding Paths
```bash
/                     # Root directory (top of filesystem)
~                     # Home directory shortcut
.                     # Current directory
..                    # Parent directory
/home/user/file.txt   # Absolute path (starts from root)
./file.txt            # Relative path (from current directory)
../file.txt           # Relative path (one directory up)
```

---

## 2. FILE OPERATIONS

### Creating Files & Directories
```bash
touch file.txt                # Create empty file or update timestamp
touch file1.txt file2.txt     # Create multiple files
mkdir dirname                 # Create directory
mkdir -p dir1/dir2/dir3       # Create nested directories
mkdir dir1 dir2 dir3          # Create multiple directories
echo "text" > file.txt        # Create file with content (overwrites)
echo "more text" >> file.txt  # Append to file
cat > file.txt                # Create file (type content, Ctrl+D to save)
```

### Viewing Files
```bash
cat file.txt          # Display entire file
cat file1.txt file2.txt  # Display multiple files
less file.txt         # View file page by page (q to quit)
more file.txt         # View file page by page (older)
head file.txt         # Show first 10 lines
head -n 20 file.txt   # Show first 20 lines
tail file.txt         # Show last 10 lines
tail -n 20 file.txt   # Show last 20 lines
tail -f file.txt      # Follow file updates (for logs)
wc file.txt           # Count lines, words, characters
wc -l file.txt        # Count lines only
wc -w file.txt        # Count words only
nl file.txt           # Number lines
```

### Copying Files & Directories
```bash
cp source.txt dest.txt         # Copy file
cp file.txt /path/to/dir/      # Copy to directory
cp file1.txt file2.txt dir/    # Copy multiple files to directory
cp -i source.txt dest.txt      # Interactive (ask before overwrite)
cp -r sourcedir/ destdir/      # Copy directory recursively
cp -v source.txt dest.txt      # Verbose (show what's being done)
cp -u source.txt dest.txt      # Update (only if source is newer)
```

### Moving & Renaming
```bash
mv oldname.txt newname.txt     # Rename file
mv file.txt /path/to/dir/      # Move file
mv file1.txt file2.txt dir/    # Move multiple files
mv -i source.txt dest.txt      # Interactive (ask before overwrite)
mv -v source.txt dest.txt      # Verbose
mv dir1/ dir2/                 # Rename/move directory
```

### Deleting Files & Directories
```bash
rm file.txt           # Remove file
rm -i file.txt        # Interactive (ask confirmation)
rm -f file.txt        # Force delete (no confirmation)
rm -v file.txt        # Verbose
rm file1.txt file2.txt  # Delete multiple files
rm *.txt              # Delete all .txt files
rmdir emptydir/       # Remove empty directory only
rm -r directory/      # Remove directory and contents
rm -rf directory/     # Force remove (dangerous!)
```

### Creating Links
```bash
ln source.txt hardlink.txt      # Create hard link
ln -s source.txt symlink.txt    # Create symbolic (soft) link
ls -l                           # View links (l = symlink)
readlink symlink.txt            # Show where symlink points
```

---

## 3. FILE PERMISSIONS & OWNERSHIP

### Understanding Permissions
```
-rwxrwxrwx
│││││││││└─ Others execute
││││││││└── Others write
│││││││└─── Others read
││││││└──── Group execute
│││││└───── Group write
││││└────── Group read
│││└─────── Owner execute
││└──────── Owner write
│└───────── Owner read
└────────── File type (- = file, d = directory, l = link)
```

### Changing Permissions (Numeric)
```bash
chmod 644 file.txt    # rw-r--r-- (owner: rw, group: r, others: r)
chmod 755 file.txt    # rwxr-xr-x (owner: rwx, group: rx, others: rx)
chmod 777 file.txt    # rwxrwxrwx (all permissions - dangerous!)
chmod 600 file.txt    # rw------- (owner only)
chmod 400 file.txt    # r-------- (read-only for owner)

# Permission Numbers:
# r (read) = 4
# w (write) = 2
# x (execute) = 1
# Add them: rwx = 4+2+1 = 7, rw- = 4+2 = 6, r-x = 4+1 = 5
```

### Changing Permissions (Symbolic)
```bash
chmod u+x file.txt    # Add execute for owner (user)
chmod g+w file.txt    # Add write for group
chmod o-r file.txt    # Remove read for others
chmod a+r file.txt    # Add read for all (all)
chmod u+rwx file.txt  # Add read, write, execute for owner
chmod go-rwx file.txt # Remove all permissions for group & others
chmod +x script.sh    # Add execute for all
```

### Ownership
```bash
chown user file.txt          # Change owner
chown user:group file.txt    # Change owner and group
chown -R user dir/           # Change owner recursively
chgrp group file.txt         # Change group only
```

### Viewing Permissions
```bash
ls -l                 # Show permissions in long format
ls -ld directory/     # Show directory permissions
stat file.txt         # Detailed file information
```

---

## 4. SEARCHING & FINDING

### Finding Files
```bash
find /path -name "file.txt"       # Find by name (exact)
find /path -name "*.txt"          # Find by pattern
find /path -iname "file.txt"      # Case-insensitive search
find /path -type f                # Find files only
find /path -type d                # Find directories only
find /path -size +10M             # Find files larger than 10MB
find /path -size -1M              # Find files smaller than 1MB
find /path -mtime -7              # Modified in last 7 days
find /path -user username         # Find by owner
find /path -perm 755              # Find by permissions
find /path -empty                 # Find empty files/directories
find /path -name "*.txt" -delete  # Find and delete
```

### Searching File Content
```bash
grep "pattern" file.txt           # Search for pattern in file
grep -i "pattern" file.txt        # Case-insensitive search
grep -n "pattern" file.txt        # Show line numbers
grep -v "pattern" file.txt        # Show lines NOT matching
grep -r "pattern" /path/          # Search recursively in directory
grep -l "pattern" *.txt           # Show only filenames
grep -c "pattern" file.txt        # Count matching lines
grep -w "word" file.txt           # Match whole word only
grep -A 3 "pattern" file.txt      # Show 3 lines after match
grep -B 3 "pattern" file.txt      # Show 3 lines before match
grep -C 3 "pattern" file.txt      # Show 3 lines before and after
```

### Locating Files (faster than find)
```bash
locate filename       # Quick search (uses database)
updatedb              # Update locate database
which command         # Find location of command
whereis command       # Find binary, source, manual
type command          # Show command type (alias, builtin, file)
```

---

## 5. TEXT PROCESSING

### Viewing & Manipulating Text
```bash
sort file.txt         # Sort lines alphabetically
sort -r file.txt      # Sort in reverse
sort -n file.txt      # Sort numerically
sort -u file.txt      # Sort and remove duplicates
uniq file.txt         # Remove adjacent duplicates
uniq -c file.txt      # Count occurrences
cut -d',' -f1 file.csv     # Cut first field (comma delimited)
cut -c1-10 file.txt   # Cut characters 1-10
paste file1.txt file2.txt  # Merge files side by side
```

### Text Transformation
```bash
tr 'a-z' 'A-Z' < file.txt      # Convert lowercase to uppercase
tr -d '0-9' < file.txt         # Delete all numbers
sed 's/old/new/' file.txt      # Replace first occurrence per line
sed 's/old/new/g' file.txt     # Replace all occurrences
sed -i 's/old/new/g' file.txt  # Replace in file (in-place)
awk '{print $1}' file.txt      # Print first column
awk '{print $1, $3}' file.txt  # Print columns 1 and 3
```

### Comparing Files
```bash
diff file1.txt file2.txt      # Show differences
diff -u file1.txt file2.txt   # Unified diff format
cmp file1.txt file2.txt       # Compare binary files
comm file1.txt file2.txt      # Compare sorted files
```

---

## 6. PIPES & REDIRECTION

### Redirection Operators
```bash
command > file        # Redirect output to file (overwrite)
command >> file       # Redirect output to file (append)
command < file        # Read input from file
command 2> file       # Redirect errors to file
command &> file       # Redirect both output and errors
command 2>&1          # Redirect errors to same as output
command > /dev/null   # Discard output
```

### Pipes (|)
```bash
command1 | command2             # Pass output to next command
ls -l | grep ".txt"             # List files, then filter
cat file.txt | sort | uniq      # Chain multiple commands
ps aux | grep process           # Find process
history | grep command          # Search command history
cat file.txt | wc -l            # Count lines
```

### Useful Pipe Combinations
```bash
ls -l | less                    # Browse long listings
ps aux | grep firefox | awk '{print $2}'  # Get process ID
cat /var/log/syslog | tail -n 50 | grep error
du -h | sort -h                 # Show disk usage sorted
```

---

## 7. PROCESS MANAGEMENT

### Viewing Processes
```bash
ps                    # Show your processes
ps aux                # Show all processes (detailed)
ps -ef                # Show all processes (different format)
top                   # Real-time process monitor (q to quit)
htop                  # Better process monitor (need to install)
pgrep processname     # Find process ID by name
pidof processname     # Find process ID
```

### Managing Processes
```bash
kill PID              # Terminate process (default SIGTERM)
kill -9 PID           # Force kill process (SIGKILL)
killall processname   # Kill all processes by name
pkill processname     # Kill processes by name pattern
```

### Background & Foreground
```bash
command &             # Run command in background
jobs                  # List background jobs
fg                    # Bring job to foreground
fg %1                 # Bring job 1 to foreground
bg                    # Resume job in background
Ctrl+Z                # Suspend current process
Ctrl+C                # Terminate current process
nohup command &       # Run command immune to hangup
```

### System Monitoring
```bash
uptime                # Show system uptime
free -h               # Show memory usage
df -h                 # Show disk space
du -h                 # Show directory sizes
du -sh directory/     # Show total size of directory
top                   # CPU and memory usage
htop                  # Better process viewer
vmstat                # Virtual memory statistics
iostat                # I/O statistics
```

---

## 8. PACKAGE MANAGEMENT (Debian/Ubuntu)

### APT Commands
```bash
apt update                    # Update package list
apt upgrade                   # Upgrade installed packages
apt full-upgrade              # Upgrade with dependency changes
apt install package           # Install package
apt install -y package        # Install without confirmation
apt remove package            # Remove package (keep config)
apt purge package             # Remove package and config
apt autoremove                # Remove unused dependencies
apt search keyword            # Search for packages
apt show package              # Show package details
apt list --installed          # List installed packages
apt list --upgradable         # List upgradable packages
apt clean                     # Clean package cache
```

### Package Information
```bash
dpkg -l                       # List installed packages
dpkg -L package               # List files installed by package
dpkg -s package               # Show package status
which command                 # Find command location
```

---

## 9. NETWORKING BASICS

### Network Information
```bash
ip addr                       # Show IP addresses
ip a                          # Short form
ifconfig                      # Show network interfaces (older)
hostname                      # Show hostname
hostname -I                   # Show IP address
ping google.com               # Test connectivity
ping -c 4 google.com          # Ping 4 times
```

### Network Testing
```bash
curl https://example.com      # Fetch URL
curl -O https://url/file      # Download file
wget https://url/file         # Download file
wget -c https://url/file      # Resume download
netstat -tuln                 # Show listening ports
ss -tuln                      # Show sockets (modern)
```

### SSH & Remote
```bash
ssh user@hostname             # Connect to remote server
ssh -i keyfile user@host      # Connect with key file
ssh -p 2222 user@host         # Connect on specific port
scp file.txt user@host:/path/ # Copy file to remote
scp user@host:/path/file.txt . # Copy file from remote
```

---

## 10. FILE COMPRESSION & ARCHIVES

### TAR Archives
```bash
tar -cvf archive.tar files/   # Create tar archive
tar -xvf archive.tar          # Extract tar archive
tar -tvf archive.tar          # List contents
tar -czvf archive.tar.gz files/  # Create compressed tar.gz
tar -xzvf archive.tar.gz      # Extract tar.gz
tar -cjvf archive.tar.bz2 files/ # Create tar.bz2
tar -xjvf archive.tar.bz2     # Extract tar.bz2

# Flags: c=create, x=extract, t=list, v=verbose, f=file
#        z=gzip, j=bzip2
```

### Compression
```bash
gzip file.txt         # Compress (creates file.txt.gz)
gunzip file.txt.gz    # Decompress
gzip -d file.txt.gz   # Decompress (alternative)
bzip2 file.txt        # Better compression
bunzip2 file.txt.bz2  # Decompress bzip2
zip archive.zip files # Create zip archive
unzip archive.zip     # Extract zip archive
```

---

## 11. SYSTEM INFORMATION

### System Details
```bash
uname -a              # All system information
uname -r              # Kernel version
cat /etc/os-release   # OS information
lsb_release -a        # Distribution info
hostnamectl           # System hostname info
date                  # Current date and time
cal                   # Calendar
uptime                # System uptime
```

### Hardware Information
```bash
lscpu                 # CPU information
lsmem                 # Memory information
lsblk                 # Block devices (disks)
lsusb                 # USB devices
lspci                 # PCI devices
df -h                 # Disk space usage
free -h               # RAM usage
```

### User Information
```bash
whoami                # Current username
id                    # User and group IDs
who                   # Who is logged in
w                     # Who is logged in (detailed)
last                  # Last logged in users
```

---

## 12. USER & GROUP MANAGEMENT

### User Operations
```bash
useradd username      # Add user
useradd -m username   # Add user with home directory
passwd username       # Set password
userdel username      # Delete user
userdel -r username   # Delete user and home directory
usermod -aG group user  # Add user to group
su username           # Switch user
su -                  # Switch to root
sudo command          # Run command as superuser
sudo -i               # Login as root
```

### Group Operations
```bash
groups                # Show your groups
groups username       # Show user's groups
groupadd groupname    # Create group
groupdel groupname    # Delete group
```

---

## 13. TEXT EDITORS

### Nano (Easiest)
```bash
nano file.txt         # Open file in nano
# Ctrl+O = Save
# Ctrl+X = Exit
# Ctrl+K = Cut line
# Ctrl+U = Paste
# Ctrl+W = Search
```

### Vim (Powerful but harder)
```bash
vim file.txt          # Open file in vim
# i = Insert mode
# Esc = Normal mode
# :w = Save
# :q = Quit
# :wq = Save and quit
# :q! = Quit without saving
# dd = Delete line
# yy = Copy line
# p = Paste
```

---

## 14. BASH SCRIPTING BASICS

### Creating Scripts
```bash
#!/bin/bash           # Shebang line (first line of script)

# Variables
NAME="John"
echo "Hello $NAME"

# User Input
read -p "Enter name: " NAME

# Conditionals
if [ -f file.txt ]; then
    echo "File exists"
fi

# Loops
for i in {1..5}; do
    echo "Number $i"
done

# Make executable
chmod +x script.sh

# Run script
./script.sh
```

---

## 15. USEFUL SHORTCUTS & TRICKS

### Command Line Shortcuts
```bash
Tab                   # Auto-complete
Ctrl+C                # Cancel current command
Ctrl+D                # Exit shell / End of input
Ctrl+L                # Clear screen (or type 'clear')
Ctrl+A                # Move to beginning of line
Ctrl+E                # Move to end of line
Ctrl+U                # Delete from cursor to beginning
Ctrl+K                # Delete from cursor to end
Ctrl+W                # Delete word before cursor
Ctrl+R                # Search command history
!!                    # Repeat last command
!$                    # Last argument of previous command
!*                    # All arguments of previous command
```

### Command History
```bash
history               # Show command history
!123                  # Run command #123 from history
!grep                 # Run last grep command
history | grep command  # Search history
```

### Aliases (Shortcuts)
```bash
alias ll='ls -la'     # Create alias
alias ..='cd ..'      # Create alias
unalias ll            # Remove alias
alias                 # Show all aliases
```

---

## 16. ENVIRONMENT VARIABLES

### Working with Variables
```bash
echo $HOME            # Show home directory
echo $PATH            # Show PATH variable
echo $USER            # Show current user
printenv              # Show all environment variables
export VAR="value"    # Set environment variable
export PATH=$PATH:/new/path  # Add to PATH
```

### Configuration Files
```bash
~/.bashrc             # Bash configuration (loaded on interactive shell)
~/.bash_profile       # Loaded on login
~/.profile            # Alternative profile file
source ~/.bashrc      # Reload bashrc
```

---

## 17. WILDCARDS & PATTERNS

### Glob Patterns
```bash
*                     # Match any characters
?                     # Match single character
[abc]                 # Match a, b, or c
[a-z]                 # Match any lowercase letter
[!abc]                # Match any except a, b, c

# Examples:
ls *.txt              # All .txt files
ls file?.txt          # file1.txt, file2.txt, etc.
ls file[1-3].txt      # file1.txt, file2.txt, file3.txt
rm *.log              # Delete all .log files
cp *.jpg /backup/     # Copy all .jpg files
```

---

## 18. DISK MANAGEMENT

### Disk Operations
```bash
df -h                 # Show disk space
du -h directory/      # Show directory size
du -sh directory/     # Summary of directory size
du -h --max-depth=1   # Show size of subdirectories
ncdu                  # Interactive disk usage (need install)

# Finding large files
find / -type f -size +100M  # Files larger than 100MB
du -ah /path | sort -h | tail -20  # 20 largest items
```

---

## 19. HELPFUL UTILITIES

### Misc Commands
```bash
man command           # Manual page for command
info command          # Info page (detailed)
command --help        # Quick help
whatis command        # Brief description
apropos keyword       # Search manual pages
clear                 # Clear terminal screen
reset                 # Reset terminal
watch command         # Run command repeatedly
watch -n 5 df -h      # Run every 5 seconds
yes                   # Output 'y' repeatedly
yes | apt install pkg # Auto-confirm prompts
xargs                 # Build command from input
```

### Time & Scheduling
```bash
date                  # Current date/time
date "+%Y-%m-%d"      # Formatted date
timedatectl           # System time settings
sleep 5               # Sleep for 5 seconds
time command          # Time command execution
```

---

## 20. GETTING HELP

### Finding Information
```bash
man command           # Full manual
man -k keyword        # Search manuals
info command          # Info documentation
command --help        # Quick help
help command          # Help for built-in commands
which command         # Find command location
whereis command       # Find command, source, manual
type command          # Show command type
```

---

## 🎓 PRACTICE EXERCISES

### Exercise Set 1: File Mastery
```bash
# Create this structure from scratch:
project/
├── src/
│   ├── main.py
│   └── utils.py
├── docs/
│   └── README.md
└── tests/
    └── test_main.py

# Set permissions:
# - All .py files: 644
# - README.md: 644
# - Make a backup with tar.gz
```

### Exercise Set 2: Text Processing
```bash
# 1. Create a file with 100 lines of text
# 2. Find lines containing specific words
# 3. Sort the file
# 4. Remove duplicates
# 5. Count word frequency
```

### Exercise Set 3: Process Management
```bash
# 1. Find all processes using grep
# 2. Sort processes by memory usage
# 3. Kill a specific process
# 4. Run a long command in background
# 5. Monitor system resources
```

---

## 🔥 COMMANDS TO PRACTICE DAILY

### Essential Daily Commands:
```bash
pwd && ls -la                 # Where am I? What's here?
cd ~ && cd /tmp && cd -       # Navigate around
touch test.txt && cat test.txt  # Create and view
grep -r "pattern" .           # Search recursively
find . -name "*.txt"          # Find files
chmod +x script.sh            # Make executable
ps aux | grep process         # Find process
df -h && free -h              # Check resources
history | tail -20            # Recent commands
man command                   # Read the manual
```

---

## ⚠️ DANGEROUS COMMANDS (BE CAREFUL!)

### Never Run These Without Understanding:
```bash
rm -rf /              # DELETE EVERYTHING (with confirmation)
rm -rf /*             # DELETE EVERYTHING (dangerous!)
rm -rf ~              # Delete home directory
mkfs.ext4 /dev/sda    # Format disk (destroys data)
dd if=/dev/zero of=/dev/sda  # Wipe disk
chmod -R 777 /        # Make everything writable (security risk)
chown -R user /       # Change ownership of everything

# Always double-check paths when using:
rm -rf path/          # Make sure path is correct!
```

---

## 📖 LEARNING PATH

### Week 1: Basics
- Navigation (pwd, cd, ls)
- File operations (touch, cat, cp, mv, rm)
- Viewing (cat, less, head, tail)

### Week 2: Intermediate
- Permissions (chmod, chown)
- Searching (find, grep)
- Text processing (sort, uniq, wc)

### Week 3: Advanced
- Processes (ps, top, kill)
- Pipes & redirection
- Package management

### Week 4: Mastery
- Bash scripting
- System administration
- Networking basics

---

## 💡 PRO TIPS FOR BEGINNERS

1. **Always use `Tab` completion** - Type first few letters, press Tab
2. **Read error messages** - They usually tell you what's wrong
3. **Use `--help` first** - Before going to Google
4. **Practice in safe environment** - Use Docker container
5. **Break things** - That's how you learn (in a safe environment!)
6. **Keep a command journal** - Write down useful commands
7. **Use aliases** - For commands you run often
8. **Learn keyboard shortcuts** - Saves tons of time
9. **Read man pages** - They're detailed and helpful
10. **One command at a time** - Master basics before advanced

---

## 🚀 NEXT LEVEL SKILLS

Once comfortable with basics:
- Shell scripting (bash, zsh)
- Version control (git)
- Text editors (vim, emacs)
- System administration
- Networking & security
- Containers (Docker)
- Automation tools

---

**Remember: The best way to learn is by doing! Open a terminal and start practicing right now!**

---

# 🎯 ADVANCED TOPICS & REAL-WORLD SCENARIOS

## 21. ADVANCED GREP & REGEX

### Regular Expressions in Grep
```bash
# Basic Patterns
grep "^start" file.txt        # Lines starting with "start"
grep "end$" file.txt          # Lines ending with "end"
grep "^$" file.txt            # Empty lines
grep -v "^$" file.txt         # Non-empty lines (remove blanks)
grep "." file.txt             # Lines with at least one character

# Character Classes
grep "[0-9]" file.txt         # Lines containing digits
grep "[a-zA-Z]" file.txt      # Lines containing letters
grep "[^0-9]" file.txt        # Lines NOT containing digits
grep "^[A-Z]" file.txt        # Lines starting with uppercase

# Quantifiers
grep "a*" file.txt            # Zero or more 'a'
grep "a\+" file.txt           # One or more 'a' (escaped +)
grep "a\{3\}" file.txt        # Exactly 3 'a's
grep "a\{2,5\}" file.txt      # Between 2 and 5 'a's

# Extended Regex (use -E or egrep)
grep -E "word1|word2" file.txt    # OR operator (word1 or word2)
grep -E "^(start|begin)" file.txt # Lines starting with start or begin
grep -E "[0-9]+" file.txt         # One or more digits (no escape needed)
grep -E "([0-9]{3})-([0-9]{4})" file.txt  # Phone pattern: 123-4567

# Practical Examples
grep -E "\b[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\.[0-9]{1,3}\b" file.txt  # IP addresses
grep -E "^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Z|a-z]{2,}$" file.txt   # Email addresses
grep -E "https?://[^\s]+" file.txt  # URLs (http or https)

# Combining Grep with Other Commands
grep -r "ERROR" /var/log/ | wc -l           # Count error occurrences in logs
grep -h "pattern" *.txt | sort | uniq       # Find unique matches across files
grep -o "pattern" file.txt                  # Show only matching part, not whole line
```

---

## 22. ADVANCED FIND OPERATIONS

### Complex Find Commands
```bash
# Find and Execute Commands
find /path -name "*.log" -exec rm {} \;     # Delete all .log files
find /path -name "*.txt" -exec cp {} /backup/ \;  # Copy all .txt files
find /path -type f -exec chmod 644 {} \;    # Set permissions on all files

# Find with Multiple Conditions
find /path -name "*.txt" -and -size +1M     # .txt files larger than 1MB
find /path -name "*.log" -or -name "*.txt"  # .log OR .txt files
find /path -not -name "*.tmp"               # All files except .tmp
find /path \( -name "*.log" -o -name "*.txt" \) -size +1M  # Complex conditions

# Find by Time
find /path -mtime 0                         # Modified today
find /path -mtime -7                        # Modified in last 7 days
find /path -mtime +30                       # Modified more than 30 days ago
find /path -atime -7                        # Accessed in last 7 days
find /path -ctime -7                        # Changed in last 7 days
find /path -mmin -60                        # Modified in last 60 minutes

# Find and Show Details
find /path -name "*.txt" -ls                # Find and list with details
find /path -name "*.txt" -printf "%f %s\n"  # Custom format (name and size)

# Find Empty Files/Directories
find /path -type f -empty                   # Empty files
find /path -type d -empty                   # Empty directories
find /path -type d -empty -delete           # Delete empty directories

# Find by Permissions
find /path -perm 777                        # Exact permission 777
find /path -perm -644                       # At least 644
find /path -perm /u+w                       # User has write permission

# Practical Examples
find ~ -type f -name "*.mp4" -size +100M    # Large video files in home
find /var/log -name "*.log" -mtime +30 -delete  # Delete old logs
find . -type f -name "*.bak" -exec mv {} {}.old \;  # Rename backup files
find /tmp -type f -atime +7 -user $USER -delete     # Clean old temp files
```

---

## 23. SED - STREAM EDITOR

### Basic Sed Operations
```bash
# Substitution (Replace)
sed 's/old/new/' file.txt              # Replace first occurrence per line
sed 's/old/new/g' file.txt             # Replace all occurrences (global)
sed 's/old/new/2' file.txt             # Replace second occurrence per line
sed 's/old/new/gi' file.txt            # Replace all, case insensitive

# In-place Editing
sed -i 's/old/new/g' file.txt          # Edit file directly (Linux)
sed -i.bak 's/old/new/g' file.txt      # Edit and create backup

# Line Selection
sed -n '5p' file.txt                   # Print only line 5
sed -n '1,10p' file.txt                # Print lines 1 to 10
sed -n '10,$p' file.txt                # Print from line 10 to end
sed -n '/pattern/p' file.txt           # Print lines matching pattern

# Deletion
sed '5d' file.txt                      # Delete line 5
sed '1,10d' file.txt                   # Delete lines 1 to 10
sed '/pattern/d' file.txt              # Delete lines matching pattern
sed '/^$/d' file.txt                   # Delete empty lines
sed '/^#/d' file.txt                   # Delete comment lines

# Insertion and Append
sed '5i\New line' file.txt             # Insert before line 5
sed '5a\New line' file.txt             # Append after line 5
sed '/pattern/i\New line' file.txt     # Insert before pattern match

# Multiple Operations
sed -e 's/old/new/g' -e 's/foo/bar/g' file.txt  # Multiple substitutions
sed 's/old/new/g; s/foo/bar/g' file.txt         # Same with semicolon

# Practical Examples
sed 's/^/    /' file.txt               # Add 4 spaces at start of each line
sed 's/$/;/' file.txt                  # Add semicolon at end of each line
sed '/^$/d' file.txt                   # Remove blank lines
sed 's/  */ /g' file.txt               # Replace multiple spaces with single
sed 's/^[ \t]*//' file.txt             # Remove leading whitespace
sed 's/[ \t]*$//' file.txt             # Remove trailing whitespace
sed -n '/START/,/END/p' file.txt       # Print lines between START and END
```

---

## 24. AWK - TEXT PROCESSING POWERHOUSE

### AWK Basics
```bash
# Print Columns
awk '{print $1}' file.txt              # Print first column
awk '{print $1, $3}' file.txt          # Print columns 1 and 3
awk '{print $NF}' file.txt             # Print last column
awk '{print $1, $NF}' file.txt         # Print first and last columns

# Field Separators
awk -F: '{print $1}' /etc/passwd       # Use : as separator (print usernames)
awk -F',' '{print $1, $3}' file.csv    # Use comma for CSV files
awk 'BEGIN {FS=":"} {print $1}' file   # Set separator in BEGIN block

# Patterns and Conditions
awk '/pattern/' file.txt               # Print lines matching pattern
awk '$1 == "value"' file.txt           # Print if column 1 equals value
awk '$3 > 100' file.txt                # Print if column 3 > 100
awk '$1 ~ /pattern/' file.txt          # Print if column 1 matches pattern
awk 'NR > 1' file.txt                  # Skip header (print from line 2)

# Calculations
awk '{sum += $1} END {print sum}' file.txt        # Sum of column 1
awk '{sum += $1} END {print sum/NR}' file.txt     # Average of column 1
awk '{if($1 > max) max=$1} END {print max}' file  # Maximum value

# Built-in Variables
awk '{print NR, $0}' file.txt          # NR = Line number
awk '{print NF}' file.txt              # NF = Number of fields
awk 'END {print NR}' file.txt          # Total number of lines
awk '{print FILENAME, $0}' file.txt    # FILENAME = Current file name

# Practical Examples
awk '{print $1, $2}' file.txt | column -t  # Pretty print columns
ps aux | awk '$3 > 50 {print $2, $11}'     # Processes using >50% CPU
df -h | awk 'NR > 1 {print $5, $6}'        # Disk usage percentage and mount
awk -F: '{print $1}' /etc/passwd | sort    # List all usernames sorted
awk '{total += $3} END {print "Total:", total}' sales.txt  # Sum sales column

# Multiple Operations
awk '{print "User:", $1, "UID:", $3}' /etc/passwd  # Custom format
awk 'BEGIN {print "Start"} {print $1} END {print "End"}' file  # Begin/End blocks
```

---

## 25. FILE SYSTEM HIERARCHY (Important Directories)

### Understanding Linux Directory Structure
```bash
/                   # Root directory - top of the file system tree
│
├── /bin            # Essential user binaries (ls, cat, cp, mv, etc.)
│                   # Commands needed in single-user mode
│
├── /sbin           # System binaries (fsck, reboot, ifconfig)
│                   # Commands for system administration (usually require root)
│
├── /etc            # Configuration files for system and applications
│   ├── /etc/passwd         # User account information
│   ├── /etc/group          # Group information
│   ├── /etc/hosts          # Static hostname to IP mappings
│   ├── /etc/fstab          # File system mount information
│   ├── /etc/ssh/           # SSH configuration
│   └── /etc/apt/           # Package manager configuration (Debian/Ubuntu)
│
├── /home           # User home directories
│   ├── /home/user1         # First user's home
│   └── /home/user2         # Second user's home
│
├── /root           # Root user's home directory (separate from /home)
│
├── /var            # Variable data (logs, databases, websites, temp files)
│   ├── /var/log/           # System and application logs
│   ├── /var/www/           # Web server files (Apache, Nginx)
│   ├── /var/tmp/           # Temporary files (preserved between reboots)
│   └── /var/cache/         # Application cache data
│
├── /tmp            # Temporary files (deleted on reboot)
│                   # World-writable directory
│
├── /usr            # User programs and data (read-only)
│   ├── /usr/bin/           # User commands and applications
│   ├── /usr/sbin/          # System administration programs
│   ├── /usr/lib/           # Libraries for /usr/bin and /usr/sbin
│   ├── /usr/local/         # Locally installed software (not from package manager)
│   └── /usr/share/         # Shared data (docs, icons, fonts)
│
├── /opt            # Optional software packages (third-party apps)
│                   # Example: /opt/google/chrome
│
├── /boot           # Boot loader files (kernel, initrd)
│                   # Files needed to boot the system
│
├── /dev            # Device files (hard drives, terminals, USB devices)
│   ├── /dev/sda            # First SATA/SCSI disk
│   ├── /dev/null           # Null device (discards all data)
│   └── /dev/random         # Random number generator
│
├── /proc           # Virtual filesystem with process and kernel info
│   ├── /proc/cpuinfo       # CPU information
│   ├── /proc/meminfo       # Memory information
│   └── /proc/[pid]/        # Information about process [pid]
│
├── /sys            # Virtual filesystem with device and driver info
│                   # Interface to kernel data structures
│
├── /mnt            # Temporary mount point for filesystems
│                   # For manually mounted drives
│
├── /media          # Mount points for removable media
│   └── /media/usb          # USB drives auto-mounted here
│
├── /lib            # Essential shared libraries and kernel modules
│                   # Libraries needed by /bin and /sbin
│
└── /srv            # Service data (web servers, FTP, etc.)
                    # Data for services provided by the system

# Common Commands to Explore
ls -la /etc/        # View system configuration files
ls -la /var/log/    # View log files
ls -la /home/       # View user home directories
cat /etc/passwd     # View user accounts
cat /proc/cpuinfo   # View CPU information
df -h               # View mounted filesystems
du -sh /var/*       # Check size of /var subdirectories
```

---

## 26. SYSTEM LOGS & TROUBLESHOOTING

### Important Log Files
```bash
# Common Log Locations
/var/log/syslog         # General system log (Debian/Ubuntu)
/var/log/messages       # General system log (RHEL/CentOS)
/var/log/auth.log       # Authentication logs (login attempts)
/var/log/kern.log       # Kernel logs
/var/log/dmesg          # Boot messages
/var/log/apt/           # Package manager logs
/var/log/nginx/         # Nginx web server logs
/var/log/apache2/       # Apache web server logs

# Viewing Logs
tail -f /var/log/syslog                    # Follow log in real-time
tail -n 100 /var/log/syslog                # Last 100 lines
head -n 50 /var/log/syslog                 # First 50 lines
less /var/log/syslog                       # Browse with pagination
grep "error" /var/log/syslog               # Search for errors
grep -i "fail" /var/log/auth.log           # Failed login attempts

# Systemd Journal (Modern Systems)
journalctl                                 # View all journal logs
journalctl -f                              # Follow journal in real-time
journalctl -n 50                           # Last 50 entries
journalctl -u nginx                        # Logs for specific service
journalctl --since today                   # Logs from today
journalctl --since "2024-01-01"            # Logs since specific date
journalctl --since "1 hour ago"            # Logs from last hour
journalctl -p err                          # Only error priority and higher
journalctl -k                              # Kernel messages only

# Analyzing Logs
grep -c "ERROR" /var/log/syslog            # Count errors
awk '/ERROR/ {print $5}' /var/log/syslog   # Extract specific error info
tail -f /var/log/syslog | grep --color "ERROR"  # Highlight errors in real-time

# Dmesg (Kernel Ring Buffer)
dmesg                                      # Show kernel messages
dmesg | grep -i error                      # Kernel errors
dmesg | grep -i usb                        # USB device messages
dmesg -T                                   # Show with human-readable timestamps
dmesg -w                                   # Follow kernel messages

# Last Commands (User Activity)
last                                       # Recent logins
last -n 10                                 # Last 10 logins
last username                              # Logins by specific user
lastb                                      # Failed login attempts (requires root)
who                                        # Currently logged in users
w                                          # Detailed current user activity
```

---

## 27. ENVIRONMENT & SHELL CONFIGURATION

### Understanding Shell Configuration Files
```bash
# Login Shell Configuration (Executed in Order)
/etc/profile                # System-wide profile (all users)
~/.bash_profile            # User's personal profile (login shells)
~/.bash_login              # Alternative to .bash_profile
~/.profile                 # Alternative to above (POSIX compatible)

# Non-login Shell Configuration
~/.bashrc                  # Executed for interactive non-login shells
/etc/bash.bashrc          # System-wide bashrc

# Logout
~/.bash_logout            # Executed when logging out

# Common Customizations in ~/.bashrc
```

### Example ~/.bashrc Customizations
```bash
# Aliases - Create shortcuts for common commands
alias ll='ls -alF'                    # Detailed listing
alias la='ls -A'                      # List all except . and ..
alias l='ls -CF'                      # Column format
alias ..='cd ..'                      # Go up one directory
alias ...='cd ../..'                  # Go up two directories
alias update='sudo apt update && sudo apt upgrade'  # Update system
alias cls='clear'                     # Clear screen
alias grep='grep --color=auto'        # Colorize grep output
alias h='history'                     # Short history command
alias path='echo $PATH | tr ":" "\n"' # Display PATH clearly

# Custom Functions
mkcd() {
    mkdir -p "$1" && cd "$1"          # Create directory and cd into it
}

extract() {                            # Extract any archive
    if [ -f $1 ]; then
        case $1 in
            *.tar.gz)  tar xvzf $1    ;;
            *.tar.bz2) tar xvjf $1    ;;
            *.zip)     unzip $1       ;;
            *.rar)     unrar x $1     ;;
            *)         echo "Unknown archive format" ;;
        esac
    fi
}

# Custom Prompt (PS1)
PS1='\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\$ '
# \u = username, \h = hostname, \w = working directory

# Environment Variables
export EDITOR=nano                     # Default text editor
export VISUAL=nano                     # Visual editor
export HISTSIZE=10000                  # Commands in memory
export HISTFILESIZE=20000              # Commands in history file
export HISTCONTROL=ignoredups          # Ignore duplicate commands
export HISTTIMEFORMAT="%F %T "         # Add timestamps to history

# PATH Modifications
export PATH="$HOME/bin:$PATH"          # Add personal bin to PATH
export PATH="$PATH:/opt/custom/bin"    # Add custom directory

# Source the bashrc to apply changes
source ~/.bashrc                       # Reload bashrc without logout
```

---

## 28. CRON JOBS - TASK SCHEDULING

### Understanding Cron
```bash
# Cron Format: MIN HOUR DAY MONTH WEEKDAY COMMAND
# MIN:     0-59
# HOUR:    0-23
# DAY:     1-31
# MONTH:   1-12
# WEEKDAY: 0-7 (0 and 7 are Sunday)
# * means "every"

# Cron Commands
crontab -e          # Edit your crontab (personal cron jobs)
crontab -l          # List your cron jobs
crontab -r          # Remove your crontab
crontab -u user -e  # Edit another user's crontab (root only)

# Cron Examples
# Run every minute
* * * * * /path/to/script.sh

# Run every hour at minute 0
0 * * * * /path/to/script.sh

# Run at 2:30 AM every day
30 2 * * * /path/to/script.sh

# Run at midnight every day
0 0 * * * /path/to/script.sh

# Run every Monday at 9 AM
0 9 * * 1 /path/to/script.sh

# Run on the 1st of every month at midnight
0 0 1 * * /path/to/script.sh

# Run every 15 minutes
*/15 * * * * /path/to/script.sh

# Run every 6 hours
0 */6 * * * /path/to/script.sh

# Run Monday-Friday at 8:30 AM
30 8 * * 1-5 /path/to/script.sh

# Run on weekends only at noon
0 12 * * 0,6 /path/to/script.sh

# Special Strings
@reboot /path/to/script.sh        # Run at startup
@yearly /path/to/script.sh        # Run once a year (0 0 1 1 *)
@monthly /path/to/script.sh       # Run once a month (0 0 1 * *)
@weekly /path/to/script.sh        # Run once a week (0 0 * * 0)
@daily /path/to/script.sh         # Run once a day (0 0 * * *)
@hourly /path/to/script.sh        # Run once an hour (0 * * * *)

# Practical Examples
# Backup database every night at 2 AM
0 2 * * * /usr/local/bin/backup-db.sh >> /var/log/backup.log 2>&1

# Clean temp files every Sunday at 3 AM
0 3 * * 0 find /tmp -type f -atime +7 -delete

# Check disk space every hour and log
0 * * * * df -h >> /var/log/disk-usage.log

# System-wide cron directories
/etc/cron.daily/     # Scripts run daily
/etc/cron.hourly/    # Scripts run hourly
/etc/cron.weekly/    # Scripts run weekly
/etc/cron.monthly/   # Scripts run monthly
```

---

## 29. SERVICES & SYSTEMCTL (Modern Systems)

### Managing Services with Systemd
```bash
# Service Management
systemctl start service_name         # Start a service
systemctl stop service_name          # Stop a service
systemctl restart service_name       # Restart a service
systemctl reload service_name        # Reload config without restart
systemctl status service_name        # Check service status
systemctl enable service_name        # Enable service at boot
systemctl disable service_name       # Disable service at boot
systemctl is-active service_name     # Check if running
systemctl is-enabled service_name    # Check if enabled at boot

# Viewing Services
systemctl list-units --type=service  # List all loaded services
systemctl list-units --state=running # List running services
systemctl list-units --state=failed  # List failed services
systemctl list-unit-files            # List all unit files

# System Control
systemctl reboot                     # Reboot system
systemctl poweroff                   # Power off system
systemctl suspend                    # Suspend system
systemctl hibernate                  # Hibernate system

# Logs for Services
journalctl -u service_name           # View logs for specific service
journalctl -u service_name -f        # Follow logs in real-time
journalctl -u service_name --since today  # Today's logs

# Common Services Examples
systemctl status nginx               # Check nginx status
systemctl restart apache2            # Restart Apache
systemctl enable ssh                 # Enable SSH at boot
systemctl stop mysql                 # Stop MySQL
systemctl reload nginx               # Reload nginx config

# Creating Custom Service (Basic)
# Create file: /etc/systemd/system/myapp.service
[Unit]
Description=My Application
After=network.target

[Service]
ExecStart=/usr/bin/python3 /path/to/app.py
Restart=always
User=myuser

[Install]
WantedBy=multi-user.target

# After creating service file:
systemctl daemon-reload              # Reload systemd
systemctl start myapp                # Start your service
systemctl enable myapp               # Enable at boot
```

---

## 30. NETWORKING DEEP DIVE

### Network Configuration & Testing
```bash
# Network Interfaces
ip link show                         # Show all network interfaces
ip link set eth0 up                  # Bring interface up
ip link set eth0 down                # Bring interface down
ip addr show                         # Show IP addresses
ip addr add 192.168.1.10/24 dev eth0 # Add IP address
ip route show                        # Show routing table
ip route add default via 192.168.1.1 # Add default gateway

# DNS Resolution
nslookup google.com                  # Query DNS server
dig google.com                       # Detailed DNS query
dig google.com +short                # Short answer
host google.com                      # Simple DNS lookup
cat /etc/resolv.conf                 # View DNS configuration

# Network Testing
ping -c 4 google.com                 # Ping 4 times
ping6 ipv6.google.com                # Ping IPv6
traceroute google.com                # Show route to destination
tracepath google.com                 # Alternative to traceroute
mtr google.com                       # Continuous traceroute (install needed)

# Port & Connection Testing
netstat -tuln                        # Show listening ports
netstat -tupn                        # Show all connections with programs
ss -tuln                             # Modern alternative to netstat
ss -tulnp                            # With process information
lsof -i :80                          # What's using port 80
lsof -i -P                           # All network connections

# Testing Specific Ports
telnet google.com 80                 # Test if port is open
nc -zv google.com 80                 # Netcat port check
curl -I https://google.com           # HTTP headers only
curl -v https://google.com           # Verbose output

# Download & Upload Speed
wget --spider https://google.com     # Test without downloading
curl -w "@-" -o /dev/null -s https://google.com <<< '%{time_total}\n'  # Time to download
wget -O /dev/null https://example.com/file  # Download test

# Network Statistics
netstat -s                           # Network statistics
ss -s                                # Socket statistics
iftop                                # Real-time bandwidth (install needed)
nethogs                              # Network usage by process (install needed)

# Firewall (UFW - Ubuntu)
ufw status                           # Check firewall status
ufw enable                           # Enable firewall
ufw disable                          # Disable firewall
ufw allow 22                         # Allow SSH port
ufw deny 80                          # Deny HTTP port
ufw allow from 192.168.1.0/24        # Allow from specific subnet
ufw delete allow 80                  # Remove rule

# Firewall (iptables - Advanced)
iptables -L                          # List all rules
iptables -L -n -v                    # Verbose with numbers
iptables -A INPUT -p tcp --dport 22 -j ACCEPT   # Allow SSH
iptables -A INPUT -j DROP            # Drop all other input

# Hostname
hostname                             # Show hostname
hostname -I                          # Show IP address
hostnamectl set-hostname newname     # Change hostname (systemd)
```

---

## 31. BASH SCRIPTING ADVANCED

### Script Structure & Best Practices
```bash
#!/bin/bash
#
# Script Name: example.sh
# Description: What this script does
# Author: Your Name
# Date: 2024-01-01
#

# Exit on error
set -e          # Exit if any command fails
set -u          # Exit if undefined variable is used
set -o pipefail # Exit if any command in pipe fails

# Variables
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" && pwd)"
LOG_FILE="/var/log/myscript.log"
DATE=$(date +%Y-%m-%d)

# Functions
log_message() {
    echo "[$(date +'%Y-%m-%d %H:%M:%S')] $1" | tee -a "$LOG_FILE"
}

error_exit() {
    log_message "ERROR: $1"
    exit 1
}

# Main script
log_message "Script started"

# Check if running as root
if [[ $EUID -ne 0 ]]; then
    error_exit "This script must be run as root"
fi

# Command line arguments
if [ $# -eq 0 ]; then
    echo "Usage: $0 <argument>"
    exit 1
fi

log_message "Script completed successfully"
```

### Conditional Statements
```bash
# If-Else
if [ condition ]; then
    echo "Condition is true"
elif [ other_condition ]; then
    echo "Other condition is true"
else
    echo "All conditions false"
fi

# File Tests
if [ -f /path/file ]; then echo "File exists"; fi
if [ -d /path/dir ]; then echo "Directory exists"; fi
if [ -r /path/file ]; then echo "File is readable"; fi
if [ -w /path/file ]; then echo "File is writable"; fi
if [ -x /path/file ]; then echo "File is executable"; fi
if [ -s /path/file ]; then echo "File is not empty"; fi
if [ ! -f /path/file ]; then echo "File does not exist"; fi

# String Tests
if [ -z "$var" ]; then echo "Variable is empty"; fi
if [ -n "$var" ]; then echo "Variable is not empty"; fi
if [ "$str1" = "$str2" ]; then echo "Strings are equal"; fi
if [ "$str1" != "$str2" ]; then echo "Strings are not equal"; fi

# Numeric Comparisons
if [ $num1 -eq $num2 ]; then echo "Equal"; fi
if [ $num1 -ne $num2 ]; then echo "Not equal"; fi
if [ $num1 -gt $num2 ]; then echo "Greater than"; fi
if [ $num1 -lt $num2 ]; then echo "Less than"; fi
if [ $num1 -ge $num2 ]; then echo "Greater or equal"; fi
if [ $num1 -le $num2 ]; then echo "Less or equal"; fi

# Logical Operators
if [ condition1 ] && [ condition2 ]; then echo "Both true"; fi
if [ condition1 ] || [ condition2 ]; then echo "At least one true"; fi

# Case Statement
case $variable in
    pattern1)
        echo "Matched pattern 1"
        ;;
    pattern2)
        echo "Matched pattern 2"
        ;;
    *)
        echo "No match"
        ;;
esac
```

### Loops
```bash
# For Loop - Range
for i in {1..10}; do
    echo "Number: $i"
done

# For Loop - Files
for file in *.txt; do
    echo "Processing $file"
done

# For Loop - Array
files=(file1.txt file2.txt file3.txt)
for file in "${files[@]}"; do
    echo "Processing $file"
done

# For Loop - C-style
for ((i=0; i<10; i++)); do
    echo "Counter: $i"
done

# While Loop
counter=0
while [ $counter -lt 10 ]; do
    echo "Counter: $counter"
    ((counter++))
done

# While Loop - Reading File
while IFS= read -r line; do
    echo "Line: $line"
done < file.txt

# Until Loop
counter=0
until [ $counter -ge 10 ]; do
    echo "Counter: $counter"
    ((counter++))
done

# Loop Control
for i in {1..10}; do
    if [ $i -eq 5 ]; then
        continue    # Skip iteration
    fi
    if [ $i -eq 8 ]; then
        break       # Exit loop
    fi
    echo $i
done
```

### Arrays
```bash
# Declare Array
fruits=("apple" "banana" "orange")
declare -a numbers=(1 2 3 4 5)

# Access Elements
echo ${fruits[0]}        # First element
echo ${fruits[@]}        # All elements
echo ${fruits[*]}        # All elements (alternative)
echo ${#fruits[@]}       # Array length
echo ${fruits[@]:1:2}    # Slice (from index 1, 2 elements)

# Add Elements
fruits+=("grape")        # Append
fruits[3]="mango"        # Set specific index

# Loop Through Array
for fruit in "${fruits[@]}"; do
    echo $fruit
done

# Associative Arrays (Hash/Dictionary)
declare -A user
user[name]="John"
user[age]=30
user[city]="NYC"

echo ${user[name]}       # Access value
echo ${!user[@]}         # All keys
echo ${user[@]}          # All values
```

### Functions with Return Values
```bash
# Function with Return Code
check_file() {
    if [ -f "$1" ]; then
        return 0    # Success
    else
        return 1    # Failure
    fi
}

# Using function
if check_file "/etc/passwd"; then
    echo "File exists"
fi

# Function with Output
get_timestamp() {
    echo $(date +%Y-%m-%d_%H-%M-%S)
}

# Capture output
timestamp=$(get_timestamp)
echo "Timestamp: $timestamp"

# Function with Arguments
greet_user() {
    local name=$1      # Local variable
    local age=$2
    echo "Hello $name, you are $age years old"
}

greet_user "Alice" 25
```

---

## 32. SECURITY BEST PRACTICES

### User Security
```bash
# Password Management
passwd                              # Change your password
passwd username                     # Change another user's password (root)
chage -l username                   # View password aging info
chage -M 90 username                # Set password max age to 90 days
chage -E 2024-12-31 username        # Set account expiry date

# User Account Security
usermod -L username                 # Lock user account
usermod -U username                 # Unlock user account
userdel -r username                 # Delete user and home directory
last                                # Show recent logins
lastb                               # Show failed login attempts
who                                 # Show who is logged in
w                                   # Show who is logged in and what they're doing

# Sudo Configuration
visudo                              # Edit sudoers file safely
# Add user to sudoers: username ALL=(ALL:ALL) ALL
# Add user to sudo group: usermod -aG sudo username

# File Permission Security
chmod 600 ~/.ssh/id_rsa             # SSH private key (read/write owner only)
chmod 644 ~/.ssh/id_rsa.pub         # SSH public key
chmod 700 ~/.ssh                    # SSH directory
chmod 755 /var/www/html             # Web directory
chmod 400 /path/to/secrets.txt      # Read-only for owner

# Find Security Issues
find / -perm -4000 2>/dev/null      # Find SUID files
find / -perm -2000 2>/dev/null      # Find SGID files
find / -type f -perm 0777 2>/dev/null  # Find world-writable files
find /home -name "*.ssh" 2>/dev/null   # Find SSH directories

# Check for Rootkits & Malware (install needed)
# rkhunter --check                  # Rootkit hunter
# chkrootkit                        # Check for rootkits
# clamscan -r /path                 # ClamAV virus scan
```

### SSH Security
```bash
# SSH Configuration (/etc/ssh/sshd_config)
# Recommended settings:
# PermitRootLogin no                # Disable root login
# PasswordAuthentication no         # Use key-based auth only
# Port 2222                         # Change default port
# AllowUsers user1 user2            # Only allow specific users
# MaxAuthTries 3                    # Limit login attempts

# Generate SSH Key Pair
ssh-keygen -t ed25519 -C "your_email@example.com"  # Modern, secure
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"  # RSA 4096-bit

# Copy Public Key to Server
ssh-copy-id user@hostname           # Easy way
# Or manually:
cat ~/.ssh/id_rsa.pub | ssh user@host "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"

# SSH Agent (for key management)
eval "$(ssh-agent -s)"              # Start SSH agent
ssh-add ~/.ssh/id_rsa               # Add key to agent
ssh-add -l                          # List loaded keys

# SSH Tunneling (Port Forwarding)
ssh -L 8080:localhost:80 user@host  # Local port forwarding
ssh -R 8080:localhost:80 user@host  # Remote port forwarding
ssh -D 8080 user@host               # Dynamic SOCKS proxy

# SSH Config File (~/.ssh/config)
Host myserver
    HostName 192.168.1.100
    User myuser
    Port 2222
    IdentityFile ~/.ssh/mykey

# Then connect with: ssh myserver
```

---

## 33. PERFORMANCE MONITORING & OPTIMIZATION

### System Performance
```bash
# CPU & Memory
top                                 # Interactive process viewer
htop                                # Better interactive viewer (install needed)
uptime                              # System load average
mpstat                              # CPU usage statistics (install sysstat)
vmstat 2 10                         # Virtual memory stats (2 sec, 10 times)
free -h                             # Memory usage
cat /proc/meminfo                   # Detailed memory info
cat /proc/cpuinfo                   # CPU information
lscpu                               # CPU architecture info

# Disk I/O
iostat -x 2 5                       # I/O statistics (2 sec, 5 times)
iotop                               # I/O by process (install needed)
df -h                               # Disk space
df -i                               # Inode usage
du -sh /path/*                      # Directory sizes
du -sh * | sort -h                  # Sorted by size
ncdu /path                          # Interactive disk usage (install needed)

# Process Monitoring
ps aux                              # All processes
ps aux --sort=-%mem | head          # Top memory consumers
ps aux --sort=-%cpu | head          # Top CPU consumers
pstree                              # Process tree
pgrep -a firefox                    # Find process by name

# Network Performance
iftop                               # Network bandwidth (install needed)
nethogs                             # Network per process (install needed)
nload                               # Network load monitor (install needed)
iperf3 -s                           # Network performance test (server)
iperf3 -c server_ip                 # Network performance test (client)

# System Calls & Debugging
strace -p PID                       # Trace system calls of process
ltrace -p PID                       # Trace library calls
lsof -p PID                         # Open files by process
lsof /path/to/file                  # Processes using file

# Performance Analysis
sar -u 2 5                          # CPU usage (2 sec, 5 times)
sar -r 2 5                          # Memory usage
sar -d 2 5                          # Disk I/O
sar -n DEV 2 5                      # Network statistics
```

---

## 34. BACKUP & RECOVERY STRATEGIES

### Backup Methods
```bash
# Simple File Backup with tar
tar -czf backup_$(date +%Y%m%d).tar.gz /path/to/backup
tar -czf backup.tar.gz --exclude='*.log' /path/to/backup

# Incremental Backup
tar -czf full-backup.tar.gz /path/to/backup
tar -czf incremental-backup.tar.gz --listed-incremental=snapshot.file /path/to/backup

# Extract Backups
tar -xzf backup.tar.gz -C /restore/location

# Rsync Backups (Efficient)
rsync -avz /source/ /destination/              # Local backup
rsync -avz /source/ user@host:/destination/    # Remote backup
rsync -avz --delete /source/ /destination/     # Mirror (delete extra files)
rsync -avz --exclude='*.log' /source/ /dest/   # Exclude files
rsync -avzP /source/ /dest/                    # With progress

# Automated Backup Script Example
#!/bin/bash
BACKUP_DIR="/backups"
SOURCE="/home /etc /var/www"
DATE=$(date +%Y%m%d_%H%M%S)
BACKUP_FILE="$BACKUP_DIR/backup_$DATE.tar.gz"

# Create backup
tar -czf "$BACKUP_FILE" $SOURCE 2>/dev/null

# Keep only last 7 days
find "$BACKUP_DIR" -name "backup_*.tar.gz" -mtime +7 -delete

# Log result
if [ $? -eq 0 ]; then
    echo "[$(date)] Backup successful: $BACKUP_FILE" >> /var/log/backup.log
else
    echo "[$(date)] Backup failed!" >> /var/log/backup.log
fi

# Database Backups (MySQL/MariaDB)
mysqldump -u root -p database_name > backup.sql
mysqldump -u root -p --all-databases > all_databases.sql
mysql -u root -p database_name < backup.sql   # Restore

# Database Backup (PostgreSQL)
pg_dump database_name > backup.sql
pg_dumpall > all_databases.sql
psql database_name < backup.sql               # Restore
```

---

## 35. QUICK REFERENCE - ONE-LINERS

### Useful One-Line Commands
```bash
# Find and replace in multiple files
find . -name "*.txt" -exec sed -i 's/old/new/g' {} \;

# Find largest files
find / -type f -exec du -h {} \; | sort -rh | head -20

# Find files modified in last 24 hours
find /path -type f -mtime -1

# Kill all processes by name
pkill -9 process_name

# Monitor log file for specific pattern
tail -f /var/log/syslog | grep --color "ERROR"

# Count files in directory
ls -1 | wc -l

# Create directory and cd into it
mkdir -p /path/to/dir && cd $_

# Quick HTTP server (Python 3)
python3 -m http.server 8000

# Download entire website
wget -r -p -k -np https://example.com

# Find duplicate files
find . -type f -exec md5sum {} \; | sort | uniq -w32 -dD

# Check which ports are listening
ss -tuln | grep LISTEN

# Generate random password
openssl rand -base64 32

# Convert file encoding
iconv -f UTF-8 -t ISO-8859-1 input.txt > output.txt

# Batch rename files
for f in *.txt; do mv "$f" "${f%.txt}.bak"; done

# Archive and compress each file separately
for f in *; do tar -czf "$f.tar.gz" "$f"; done

# Find broken symbolic links
find . -type l ! -exec test -e {} \; -print

# Show directory tree (without tree command)
ls -R | grep ":$" | sed -e 's/:$//' -e 's/[^-][^\/]*\//--/g' -e 's/^/   /' -e 's/-/|/'

# Check if port is open
timeout 1 bash -c "cat < /dev/null > /dev/tcp/google.com/80" && echo "Port open"

# Get external IP address
curl ifconfig.me
curl ipinfo.io/ip

# Calculate directory size excluding subdirectories
du -sh */ | sort -h

# Monitor command every 2 seconds
watch -n 2 'command'

# Create file with specific size (1GB)
dd if=/dev/zero of=testfile bs=1M count=1024

# Find files with specific extension and compress
find . -name "*.log" -type f -print0 | xargs -0 tar -czf logs.tar.gz

# Show 10 most used commands from history
history | awk '{print $2}' | sort | uniq -c | sort -rn | head -10

# Find and delete empty directories
find . -type d -empty -delete

# Copy preserving structure
rsync -av --include='*/' --include='*.txt' --exclude='*' source/ dest/

# Monitor memory usage of process
watch -n 1 'ps aux | grep process_name'

# Create multiple directories with one command
mkdir -p project/{src,bin,docs,tests}

# Find files and show size in human readable format
find . -type f -printf "%s\t%p\n" | sort -n | numfmt --to=iec-i --suffix=B

# Show file changes in real-time
watch -d -n 1 'cat file.txt'
```

---

## 🎓 FINAL PRACTICE PROJECT

### Complete System Administration Task
```bash
# PROJECT: Set up a complete web server environment
# This project combines everything you've learned

# 1. Create project structure
mkdir -p ~/webserver/{www,logs,backups,scripts}

# 2. Install necessary packages
sudo apt update
sudo apt install nginx -y

# 3. Create a simple website
cat > ~/webserver/www/index.html <<'EOF'
<!DOCTYPE html>
<html>
<head><title>My Server</title></head>
<body><h1>Welcome to my Linux web server!</h1></body>
</html>
EOF

# 4. Set proper permissions
chmod 755 ~/webserver/www
chmod 644 ~/webserver/www/index.html

# 5. Create backup script
cat > ~/webserver/scripts/backup.sh <<'EOF'
#!/bin/bash
DATE=$(date +%Y%m%d)
tar -czf ~/webserver/backups/www_backup_$DATE.tar.gz ~/webserver/www/
find ~/webserver/backups/ -name "www_backup_*.tar.gz" -mtime +7 -delete
EOF

chmod +x ~/webserver/scripts/backup.sh

# 6. Create log monitoring script
cat > ~/webserver/scripts/monitor_logs.sh <<'EOF'
#!/bin/bash
tail -f /var/log/nginx/access.log | grep --line-buffered "GET" | \
while read line; do
    echo "[$(date)] $line" >> ~/webserver/logs/requests.log
done
EOF

chmod +x ~/webserver/scripts/monitor_logs.sh

# 7. Add cron job for daily backup (add with: crontab -e)
# 0 2 * * * ~/webserver/scripts/backup.sh

# 8. Monitor the server
watch -n 5 'df -h && free -h && ss -tuln | grep :80'

# CONGRATULATIONS! You've built a complete system!
```

---

**YOU'VE NOW COMPLETED THE COMPREHENSIVE LINUX COMMAND GUIDE!**

**Next Steps:**
1. Practice commands daily
2. Build real projects
3. Explore Linux deeper (kernel, advanced networking, containers)
4. Learn DevOps tools (Docker, Kubernetes, Ansible)
5. Get certified (Linux+, RHCSA, LFCS)

**Remember: The terminal is your superpower. Master it!**

---

# 🌩️ EC2-SPECIFIC COMMANDS & TIPS

## 36. WORKING WITH AWS EC2 INSTANCES

### EC2 Instance Metadata
```bash
# Access EC2 Instance Metadata (Only works on EC2)
curl http://169.254.169.254/latest/meta-data/              # List all metadata
curl http://169.254.169.254/latest/meta-data/instance-id   # Instance ID
curl http://169.254.169.254/latest/meta-data/instance-type # Instance type (t2.micro, etc.)
curl http://169.254.169.254/latest/meta-data/public-ipv4   # Public IP address
curl http://169.254.169.254/latest/meta-data/local-ipv4    # Private IP address
curl http://169.254.169.254/latest/meta-data/hostname      # Hostname
curl http://169.254.169.254/latest/meta-data/ami-id        # AMI ID
curl http://169.254.169.254/latest/meta-data/placement/availability-zone  # AZ
curl http://169.254.169.254/latest/meta-data/security-groups  # Security groups

# User Data (script that ran at instance launch)
curl http://169.254.169.254/latest/user-data

# Instance Identity Document
curl http://169.254.169.254/latest/dynamic/instance-identity/document

# Save instance info to file
cat > ~/ec2-info.sh <<'EOF'
#!/bin/bash
echo "=== EC2 Instance Information ==="
echo "Instance ID: $(curl -s http://169.254.169.254/latest/meta-data/instance-id)"
echo "Instance Type: $(curl -s http://169.254.169.254/latest/meta-data/instance-type)"
echo "Public IP: $(curl -s http://169.254.169.254/latest/meta-data/public-ipv4)"
echo "Private IP: $(curl -s http://169.254.169.254/latest/meta-data/local-ipv4)"
echo "Availability Zone: $(curl -s http://169.254.169.254/latest/meta-data/placement/availability-zone)"
echo "AMI ID: $(curl -s http://169.254.169.254/latest/meta-data/ami-id)"
EOF
chmod +x ~/ec2-info.sh
./ec2-info.sh
```

### Connecting to EC2 from Your Mac Terminal
```bash
# SSH Connection Format
ssh -i /path/to/key.pem username@public-ip

# Common EC2 usernames by OS:
# Amazon Linux 2/2023:  ec2-user
# Ubuntu:               ubuntu
# Debian:               admin
# RHEL:                 ec2-user
# CentOS:               centos

# Example: Connect to Ubuntu EC2
ssh -i ~/Downloads/my-key.pem ubuntu@65.2.122.74

# Fix "Permissions too open" error
chmod 400 ~/Downloads/my-key.pem

# SSH with verbose output (for troubleshooting)
ssh -v -i ~/Downloads/my-key.pem ubuntu@65.2.122.74

# Keep connection alive (prevent timeout)
ssh -i ~/Downloads/my-key.pem -o ServerAliveInterval=60 ubuntu@65.2.122.74

# Create SSH config for easy access
cat >> ~/.ssh/config <<'EOF'
Host my-ec2
    HostName 65.2.122.74
    User ubuntu
    IdentityFile ~/Downloads/my-key.pem
    ServerAliveInterval 60
EOF

# Then connect simply with:
ssh my-ec2
```

### File Transfer Between Mac and EC2
```bash
# Copy file FROM your Mac TO EC2
scp -i ~/Downloads/my-key.pem /path/to/local/file.txt ubuntu@65.2.122.74:/home/ubuntu/

# Copy file FROM EC2 TO your Mac
scp -i ~/Downloads/my-key.pem ubuntu@65.2.122.74:/home/ubuntu/file.txt ~/Desktop/

# Copy entire directory TO EC2
scp -i ~/Downloads/my-key.pem -r /path/to/local/folder ubuntu@65.2.122.74:/home/ubuntu/

# Copy entire directory FROM EC2
scp -i ~/Downloads/my-key.pem -r ubuntu@65.2.122.74:/home/ubuntu/folder ~/Desktop/

# Using rsync (better for large files)
rsync -avz -e "ssh -i ~/Downloads/my-key.pem" /local/path ubuntu@65.2.122.74:/remote/path
rsync -avz -e "ssh -i ~/Downloads/my-key.pem" ubuntu@65.2.122.74:/remote/path /local/path
```

### EC2 Storage Management
```bash
# Check disk space (important for EC2!)
df -h                           # Human-readable disk usage
df -i                           # Check inode usage

# See which directories use most space
du -sh /*                       # Size of each directory in root
du -sh /var/log/*               # Size of each log file
du -h --max-depth=1 /home       # Directory sizes one level deep

# Find largest files (EC2 storage is limited!)
find / -type f -size +100M -exec ls -lh {} \; 2>/dev/null
find /var/log -type f -size +10M -ls 2>/dev/null

# Clean up disk space
sudo apt clean                  # Clean package cache
sudo apt autoremove             # Remove unused packages
sudo journalctl --vacuum-time=3d  # Keep only 3 days of logs
find /tmp -type f -atime +7 -delete  # Delete old temp files

# Monitor disk usage in real-time
watch -n 5 df -h
```

### EC2 Resource Monitoring
```bash
# Check CPU, Memory, Disk
top                             # Interactive process viewer
htop                            # Better viewer (install: sudo apt install htop)
free -h                         # Memory usage
uptime                          # System load average

# Monitor network traffic
sudo iftop                      # Real-time bandwidth (install needed)
sudo nethogs                    # Network by process (install needed)

# Check listening ports (important for security groups)
sudo ss -tuln                   # All listening ports
sudo ss -tuln | grep LISTEN     # Only listening
sudo netstat -tuln              # Alternative command

# Check which process uses which port
sudo lsof -i :80                # What's using port 80
sudo lsof -i :22                # What's using port 22 (SSH)
sudo lsof -i :3000              # Check specific port

# Monitor everything at once
watch -n 2 'df -h; echo ""; free -h; echo ""; uptime'
```

### EC2 Security Best Practices
```bash
# Update system regularly
sudo apt update && sudo apt upgrade -y    # Ubuntu/Debian
sudo yum update -y                        # Amazon Linux/RHEL

# Check who has logged in
last                            # Recent login history
who                             # Currently logged in users
w                               # Detailed current activity
lastb                           # Failed login attempts (sudo required)

# Check for suspicious processes
ps aux | grep -v "$(whoami)"    # Processes not run by you
ps aux --sort=-%cpu | head      # Top CPU users
ps aux --sort=-%mem | head      # Top memory users

# Firewall check (UFW - Ubuntu)
sudo ufw status                 # Check firewall status
sudo ufw allow 22               # Allow SSH
sudo ufw allow 80               # Allow HTTP
sudo ufw allow 443              # Allow HTTPS
sudo ufw enable                 # Enable firewall

# Check system logs for errors
sudo tail -f /var/log/syslog    # Monitor system log
sudo tail -f /var/log/auth.log  # Monitor authentication
sudo grep -i error /var/log/syslog | tail -20  # Recent errors
sudo grep -i fail /var/log/auth.log | tail -20 # Failed logins

# Check for security updates
sudo apt update
sudo apt list --upgradable      # See available updates
```

### Common EC2 Troubleshooting
```bash
# Can't connect via SSH?
# 1. Check if instance is running (from AWS Console)
# 2. Check security group allows port 22 from your IP
# 3. Check key file permissions: chmod 400 key.pem
# 4. Verify correct username for your AMI

# Out of disk space?
df -h                           # Check usage
du -sh /* | sort -h             # Find large directories
sudo apt clean                  # Clean package cache
sudo journalctl --vacuum-time=2d  # Clean old logs

# Out of memory?
free -h                         # Check memory
ps aux --sort=-%mem | head -10  # Top memory users
sudo systemctl restart service  # Restart memory-heavy service

# High CPU usage?
top                             # Find CPU-intensive process
ps aux --sort=-%cpu | head -10  # Top CPU users
kill -9 PID                     # Kill process if needed

# Network issues?
ping 8.8.8.8                    # Test internet connectivity
ping $(curl -s http://169.254.169.254/latest/meta-data/local-ipv4)  # Test local network
curl -I https://google.com      # Test HTTP connectivity
sudo systemctl restart networking  # Restart network (if needed)

# Service won't start?
sudo systemctl status service_name      # Check service status
sudo journalctl -u service_name -n 50   # Check service logs
sudo systemctl restart service_name     # Try restart
```

### Setting Up Common Services on EC2
```bash
# Install and configure Nginx web server
sudo apt update
sudo apt install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
sudo systemctl status nginx

# Test web server
curl localhost                  # Test locally
curl http://$(curl -s http://169.254.169.254/latest/meta-data/public-ipv4)  # Test from public IP

# Web server files location
cd /var/www/html               # Default web root
sudo nano /var/www/html/index.html  # Edit homepage

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install -y nodejs
node --version
npm --version

# Install Python & pip
sudo apt update
sudo apt install python3 python3-pip -y
python3 --version
pip3 --version

# Install Docker
sudo apt update
sudo apt install docker.io -y
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER  # Add yourself to docker group
# Logout and login again for docker group to take effect

# Install Git
sudo apt update
sudo apt install git -y
git --version
git config --global user.name "Your Name"
git config --global user.email "your@email.com"
```

### EC2 Cost-Saving Tips
```bash
# Monitor your instance
uptime                          # Check how long instance has been running

# Create a shutdown script (to avoid forgetting)
cat > ~/shutdown-reminder.sh <<'EOF'
#!/bin/bash
echo "⚠️  REMINDER: This EC2 instance has been running for:"
uptime -p
echo ""
echo "Don't forget to stop the instance when done to save costs!"
echo "To stop: Go to AWS Console > EC2 > Instances > Stop"
EOF
chmod +x ~/shutdown-reminder.sh

# Add to bashrc to show on login
echo '~/shutdown-reminder.sh' >> ~/.bashrc

# Check instance type (affects cost)
curl -s http://169.254.169.254/latest/meta-data/instance-type

# Before logging out, save your work!
# Consider creating an AMI (snapshot) of your instance
# From AWS Console: Actions > Image and templates > Create image
```

### EC2 Practice Exercises
```bash
# Exercise 1: Create a system info script
cat > ~/system-info.sh <<'EOF'
#!/bin/bash
echo "====== EC2 Instance Information ======"
echo "Instance ID: $(curl -s http://169.254.169.254/latest/meta-data/instance-id)"
echo "Instance Type: $(curl -s http://169.254.169.254/latest/meta-data/instance-type)"
echo "Public IP: $(curl -s http://169.254.169.254/latest/meta-data/public-ipv4)"
echo ""
echo "====== System Resources ======"
echo "CPU Cores: $(nproc)"
echo "Total Memory: $(free -h | awk '/^Mem:/{print $2}')"
echo "Used Memory: $(free -h | awk '/^Mem:/{print $3}')"
echo "Disk Usage: $(df -h / | awk 'NR==2{print $5}')"
echo ""
echo "====== System Load ======"
uptime
echo ""
echo "====== Top 5 CPU Processes ======"
ps aux --sort=-%cpu | head -6
EOF
chmod +x ~/system-info.sh
./system-info.sh

# Exercise 2: Create a backup script for EC2
cat > ~/backup-ec2.sh <<'EOF'
#!/bin/bash
BACKUP_DIR="$HOME/backups"
DATE=$(date +%Y%m%d_%H%M%S)
INSTANCE_ID=$(curl -s http://169.254.169.254/latest/meta-data/instance-id)

mkdir -p "$BACKUP_DIR"

# Backup important directories
tar -czf "$BACKUP_DIR/backup_${INSTANCE_ID}_${DATE}.tar.gz" \
    --exclude='*.log' \
    --exclude='node_modules' \
    ~/projects ~/scripts ~/.bashrc ~/.ssh/config 2>/dev/null

echo "Backup created: $BACKUP_DIR/backup_${INSTANCE_ID}_${DATE}.tar.gz"
ls -lh "$BACKUP_DIR"
EOF
chmod +x ~/backup-ec2.sh

# Exercise 3: Setup a development environment
cat > ~/setup-dev.sh <<'EOF'
#!/bin/bash
echo "Setting up development environment..."

# Create project structure
mkdir -p ~/projects/{web,scripts,docker,backups}
mkdir -p ~/projects/web/{frontend,backend}

# Create useful aliases
cat >> ~/.bash_aliases <<'ALIASES'
alias ll='ls -alF'
alias la='ls -A'
alias l='ls -CF'
alias ..='cd ..'
alias ...='cd ../..'
alias myip='curl -s http://169.254.169.254/latest/meta-data/public-ipv4'
alias localip='curl -s http://169.254.169.254/latest/meta-data/local-ipv4'
alias instance='curl -s http://169.254.169.254/latest/meta-data/instance-id'
alias ports='sudo ss -tuln | grep LISTEN'
alias meminfo='free -h'
alias diskinfo='df -h'
ALIASES

# Source aliases
echo "source ~/.bash_aliases" >> ~/.bashrc

echo "Development environment ready!"
echo "Project directories created in ~/projects/"
echo "Useful aliases added. Run 'source ~/.bashrc' to activate them."
EOF
chmod +x ~/setup-dev.sh
```

### EC2 Quick Reference Card
```bash
# ========================================
# EC2 QUICK COMMANDS (Bookmark this!)
# ========================================

# Instance Info
curl -s http://169.254.169.254/latest/meta-data/instance-id     # Instance ID
curl -s http://169.254.169.254/latest/meta-data/public-ipv4     # Public IP
curl -s http://169.254.169.254/latest/meta-data/instance-type   # Instance type

# System Resources
free -h                 # Memory
df -h                   # Disk
top                     # CPU & Processes
uptime                  # Load average

# Network
sudo ss -tuln           # Listening ports
curl ifconfig.me        # Your public IP (alternative)
ping 8.8.8.8           # Test internet

# Logs
sudo tail -f /var/log/syslog      # System log
sudo tail -f /var/log/auth.log    # Auth log
sudo journalctl -f                # All logs (systemd)

# Updates
sudo apt update && sudo apt upgrade -y    # Update system

# Services
sudo systemctl status nginx       # Check service
sudo systemctl restart nginx      # Restart service
sudo systemctl enable nginx       # Enable on boot

# Troubleshooting
ps aux --sort=-%cpu | head       # Top CPU users
ps aux --sort=-%mem | head       # Top memory users
sudo lsof -i :80                 # What's using port 80
last                             # Login history
```

---

## 🎯 YOUR EC2 LEARNING PATH

### Week 1: EC2 Basics
- [ ] Connect to EC2 via SSH
- [ ] Explore the file system
- [ ] Practice basic commands (ls, cd, pwd, cat)
- [ ] Check instance metadata
- [ ] Monitor resources (free, df, top)

### Week 2: System Administration
- [ ] Install packages (nginx, node, docker)
- [ ] Manage services with systemctl
- [ ] Configure firewall (ufw)
- [ ] Set up automated backups
- [ ] Create shell scripts

### Week 3: Web Development
- [ ] Set up a web server (nginx/apache)
- [ ] Deploy a simple website
- [ ] Configure SSL/HTTPS
- [ ] Set up a reverse proxy
- [ ] Monitor web traffic

### Week 4: Advanced Topics
- [ ] Container deployment (Docker)
- [ ] Database setup (MySQL/PostgreSQL)
- [ ] Automated deployments
- [ ] Security hardening
- [ ] Performance optimization

---

## 💡 EC2 PRO TIPS

### 1. Save Your Work Frequently
```bash
# Always keep backups of your code/configs
rsync -avz -e "ssh -i ~/Downloads/my-key.pem" ubuntu@65.2.122.74:~/projects ~/Desktop/ec2-backup/
```

### 2. Use Screen/Tmux for Long Processes
```bash
# Install tmux
sudo apt install tmux -y

# Start tmux session
tmux new -s mysession

# Detach: Ctrl+b, then d
# Reattach: tmux attach -t mysession

# This keeps processes running even if you disconnect!
```

### 3. Monitor Costs
```bash
# Always stop (don't terminate) your instance when not in use
# Stopped instances don't incur compute charges (only storage)

# Create a reminder
echo 'echo "⚠️  Remember to STOP the EC2 instance when done!"' >> ~/.bash_logout
```

### 4. Security Reminders
```bash
# ✅ Always keep security groups restrictive
# ✅ Only open ports you need
# ✅ Use SSH keys, not passwords
# ✅ Keep system updated
# ✅ Monitor logs regularly
# ✅ Never share your .pem key file
```

### 5. Useful Custom Commands
```bash
# Add these to ~/.bashrc
alias update='sudo apt update && sudo apt upgrade -y'
alias cleanup='sudo apt autoremove -y && sudo apt clean'
alias check='df -h && echo "" && free -h && echo "" && uptime'
alias myip='curl -s http://169.254.169.254/latest/meta-data/public-ipv4'
alias logs='sudo tail -f /var/log/syslog'

# Then reload
source ~/.bashrc
```

---

**🎉 You're all set to master Linux on EC2!**

**Happy Learning! Remember:**
- Practice daily (even 15 minutes helps!)
- Don't be afraid to break things (you can always recreate)
- Read error messages carefully
- Use `man command` when stuck
- Stop your instance when not practicing to save costs!

**Your complete Linux + EC2 guide is ready. Start with Section 1 and work your way up!**
