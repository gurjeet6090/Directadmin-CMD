# Check memory usage
free -m
vmstat -s

# Find memory leaks
ps aux --sort=-%mem | head

# Clear swap usage
swapoff -a && swapon -a
