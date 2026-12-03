
## 1. Administer Linux Systems

```bash
sudo useradd -m -s /bin/bash mike # -m adds the /home/mike, -s sets the default shell
sudo usermod -aG sudo mike # Using -aG together safely adds sudo while keeping all existing group memberships intact
sudo change -M 90 mike # Sets the maximum number of days a password remains valid before the user is forced to change it
sudo systemctl enable ssh
sudo apt install nmap / sudo pacman -S nmap

```

---
## 2. Analyze Security Logs

**Auth logs**: Investigate failed logins
```
sudo grep "Failed password" /var/log/auth.log
```
output:
```Bash                     
2026-11-25T09:13:52.727953+05:30 FAAAH sudo: aswil : TTY=/dev/pts/1 ; PWD=/home/aswil ; USER=root ; COMMAND=/usr/bin/grep Failed password /var/log/auth.log
2026-11-25T09:14:50.642469+05:30 FAAAH sudo: aswil : TTY=/dev/pts/1 ; PWD=/home/aswil ; USER=root ; COMMAND=/usr/bin/grep Failed password /var/log/auth.log
2026-11-25T09:15:00.998912+05:30 FAAAH sudo: aswil : TTY=/dev/pts/1 ; PWD=/home/aswil ; USER=root ; COMMAND=/usr/bin/grep -a Failed password /var/log/auth.log
2026-11-25T09:15:19.277815+05:30 FAAAH sudo: aswil : TTY=/dev/pts/1 ; PWD=/home/aswil ; USER=root ; COMMAND=/usr/bin/grep -a Failed password /var/log/auth.log
2026-11-25T09:15:25.721259+05:30 FAAAH sudo: aswil : TTY=/dev/pts/1 ; PWD=/home/aswil ; USER=root ; COMMAND=/usr/bin/grep -a Failed password /var/log/auth.log
```

---
## 3. Build Shell Scripts

i. **Print `date`,`time`,`directory` and `current user`**
```Bash
#!/bin/bash
echo "Today is: $(date)"
echo "Current user: $(whoami)"
echo "Current folder: $(pwd)"
```
output:
```Bash
Today is: Thu Dec  3 02:47:47 PM IST 2026
Current user: aswil
Current folder: /home/aswil
```

ii. **Check if a file exists**
```bash
#!/bin/bash

FILE="/var/log/auth.log"

if [ -f "$FILE" ]; then
    echo "$FILE exists."
else
    echo "$FILE does not exist."
fi
```
output:
```Bash
/var/log/auth.log exists.
```

---
## 4. Automate Administrative Tasks

**i. Add user automatically**
```Bash
#!/bin/bash

USERNAME="$1"
GROUPS="sudo,developers"

if [ -z "$USERNAME" ]; then
    echo "Usage: $0 <username>"
    exit 1
fi

if id "$USERNAME" &>/dev/null; then
    echo "User $USERNAME already exists."
    exit 1
fi

useradd -m -s /bin/bash -G "$GROUPS" "$USERNAME"
echo "User $USERNAME created."

passwd "$USERNAME"
```

**ii. Simple package update**
```Bash
#!/bin/bash

echo "Updating system packages..."

apt-get update && apt-get upgrade -y

echo "Update complete on $(hostname)."
```

---
## 5. Create Security Monitoring Script

**i. Detect root login**
``` Bash
#!/bin/bash

LOG_FILE="/var/log/auth.log"     
EMAIL="admin@example.com"

RECENT_ROOT=$(grep "session opened for user root" "$LOG_FILE" | \
              grep "$(date '+%b %e')")

if [ -n "$RECENT_ROOT" ]; then
    echo -e "Root login detected on $(hostname):\n$RECENT_ROOT" \
        | mail -s "Security Alert: Root Login" "$EMAIL"
fi
```



