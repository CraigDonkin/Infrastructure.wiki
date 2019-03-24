Linux Cron Jobs

- Check cron jobs for write/execute permissions
- Who are the jobs run as?
- Modify the job to run your own code
- Cron service runs in the background and checs /etc/crontab file and /etc/cron.*/ directories, it also checks /var/spool/cron 
- Crontab command edits/creates/installs/lists the cron jobs
- Each use can have their own crontab
- System crontab for jobs that usually require root privs 
- /etc/crontab is system crontab file 



### Examples

`crontab -e`



The syntax is:



`1 2 3 4 5 /path/to/command arg1 arg2 `

`1 2 3 4 5 /root/script.sh`

1 - Minute 0-59

2 - Hours 0-23

3 - Day 0-31

4 - Month 0-12

5 - day of the week 0-7

Crontab for systemn jobs will look like:

`1 2 3 4 5 USERNAME /path/to/command arg1 arg2`

`1 2 3 4 5 USERNAME /root/script.sh`

### Operators

```
* - Wildcard
, - list of values
- range of values
/ step value
```

### List all cron jobs

```
crontab -l 
crontab -u username -l 
```

### Cron Locations

```
/etc/init.d
/etc/cron*
/etc/crontab
/etc/cron.allow
/etc/cron.d 
/etc/cron.deny
/etc/cron.daily
/etc/cron.hourly
/etc/cron.monthly
/etc/cron.weekly
/etc/sudoers
/etc/exports
/etc/at.allow
/etc/at.deny
/etc/anacrontab
/var/spool/cron
/var/spool/cron/crontabs/root
```

