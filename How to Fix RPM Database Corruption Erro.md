# r

This document provides a step-by-step guide for fixing the RPM database corruption error that occurs when running `yum update --skip-broken`.

## The Error

```
error: rpmdb: BDB0113 Thread/process 1903246/140590745391424 failed: BDB1507 Thread died in Berkeley DB library
error: db5 error(-30973) from dbenv->failchk: BDB0087 DB_RUNRECOVERY: Fatal error, run database recovery
error: cannot open Packages index using db5 -  (-30973)
error: cannot open Packages database in /var/lib/rpm
Error: Error: rpmdb open failed
```

## What's Happening

This error indicates that your RPM database (Berkeley DB) has become corrupted. The database is used by package managers like YUM to track installed packages on your system.

## Solution Steps

### 1. Backup Your Current RPM Database

```bash
sudo cp -a /var/lib/rpm /var/lib/rpm.backup
```

### 2. Clean the RPM Database Files

```bash
cd /var/lib/rpm
sudo rm -f __db*
```

### 3. Rebuild the RPM Database

```bash
sudo rpm --rebuilddb
```

### 4. Verify the Fix

```bash
sudo yum clean all
sudo yum update
```

### 5. If the Above Doesn't Work, Try Recovery Tools

```bash
# Install the db4-utils package if not already installed
sudo yum install db4-utils

# Run database recovery on the RPM database
sudo db_recover -v -h /var/lib/rpm
```

### 6. Advanced Alternative (If Nothing Else Works)

```bash
# Remove and rebuild the entire database (more drastic approach)
sudo rm -f /var/lib/rpm/__db*
sudo rpm --rebuilddb
sudo yum clean all
sudo yum update
```

## Additional Notes

- This issue commonly occurs after an improper system shutdown or disk errors
- The Berkeley DB (BDB) is used by RPM to store package information
- Always create a backup before attempting repairs
- If problems persist, check disk health as it could indicate hardware issues

## Related Resources

- `man rpm` for more details on RPM commands
- `man db_recover` for Berkeley DB recovery options
- RHEL/CentOS documentation on package management






