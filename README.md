# Linux / DirectAdmin Server Monitoring Commands

A handy collection of commands for monitoring server health, Apache,
PHP-FPM, logs, disk usage, and networking.

## CPU Usage

``` bash
top
```

## Load Average

``` bash
uptime
```

## RAM Usage

``` bash
free -h
```

## Disk Usage

``` bash
df -h
```

## Inode Usage

``` bash
df -i
```

## Disk I/O

``` bash
iostat -xz 1 5
```

## Connections

``` bash
ss -s
```

## Apache Status

``` bash
systemctl status httpd
```

## Apache Configuration Test

``` bash
apachectl configtest
```

## Apache Virtual Hosts

``` bash
httpd -S
```

## PHP-FPM Status (PHP 8.2)

``` bash
systemctl status php-fpm82
```

## Apache Error Log (Last 100 Lines)

``` bash
tail -100 /var/log/httpd/error_log
```

## Live 500 Errors

``` bash
tail -F /var/log/httpd/domains/*.log | awk '$9==500'
```

## Live Traffic (All Domains)

``` bash
tail -F /var/log/httpd/domains/*.log
```

## Live Access Log (HotelsForGays)

``` bash
tail -f /var/log/httpd/domains/hotelsforgays.com.log
```

## Today's Errors

``` bash
grep "$(date '+%a %b %d')" /var/log/httpd/domains/*.error.log
```

## Live PHP Errors / Warnings

``` bash
tail -F /var/log/httpd/domains/*.error.log | grep -Ei "error|fatal|warning|PHP"
```

## Live PHP-FPM Monitoring (All PHP Versions)

``` bash
tail -F /usr/local/php*/var/log/php-fpm.log
```

## Find PHP-FPM Log Location

``` bash
find /usr/local -path "*/var/log/php-fpm.log"
```

## PHP-FPM Errors / Warnings

``` bash
grep -EHi "error|warning|fatal|critical" /usr/local/php*/var/log/php-fpm.log
```

## Check max_children Warnings

``` bash
grep -Hi "max_children" /usr/local/php*/var/log/php-fpm.log
```

## Check max_children (Including Compressed Logs)

``` bash
zgrep -Hi "max_children" /usr/local/php*/var/log/php-fpm.log*
```

## Network Monitoring

``` bash
iftop
```

## Shutdown History

``` bash
last -x
```

## Last Reboot

``` bash
who -b
```

## Recent System Errors

``` bash
journalctl -p err -n 100
```

## Top 20 Largest Directories

``` bash
du -xh / 2>/dev/null | sort -hr | head -20
```

## Top 50 Largest Files

``` bash
find / -type f -printf "%s %p\n" 2>/dev/null | sort -nr | head -50 | awk '{printf "%.2f GB\t%s\n",$1/1024/1024/1024,$2}'
```
