---
icon: windows
---

# How to Fix SQL Server 2012 Service Startup Failure Caused by Model Database Corruption

## How to Fix SQL Server 2012 Service Startup Failure Caused by Model Database Corruption

### Introduction

SQL Server services may unexpectedly stop during startup when one of their system databases encounters corruption or fails during the recovery process.

In this troubleshooting case, a SQL Server 2012 Express instance repeatedly stopped during initialization because it could not recover the `model` system database. The SQL Server ERRORLOG reported Error 9003, indicating an invalid transaction log sequence.

During the recovery process, replacing the problematic system database files with the default installation templates introduced another issue: NTFS compression on the replacement files. This generated Error 5105 and prevented SQL Server from opening the database.

This article explains how the issue was diagnosed and resolved.

### 1. Understanding the SQL Server Model Database

The `model` database is one of the four primary SQL Server system databases:

* `master`
* `model`
* `msdb`
* `tempdb`

SQL Server uses the `model` database as a template whenever a new database is created.

Any custom objects, settings, or configurations stored in `model` can be inherited by newly created databases.

If the `model` database becomes corrupted or cannot complete recovery, SQL Server may fail to start successfully.

### 2. Identifying the Initial Error

During the investigation, the SQL Server ERRORLOG reported:

**Error 9003 – Transaction Log Validation Failure**

```
The log scan number (60:440:1) passed to log scan
in database 'model' is not valid.

This error may indicate data corruption or that the
log file (.ldf) does not match the data file (.mdf).
```

This error indicated a potential problem with the transaction log associated with the `model` database.

Possible causes include:

* Transaction log corruption.
* Inconsistency between the MDF and LDF files.
* Database file damage.
* Unexpected shutdown or storage-related issues.

In this case, SQL Server could not complete the recovery process for the `model` database, resulting in the service stopping.

### 3. Locating the Model Database Files

Before performing recovery, it is important to locate the SQL Server system database directory.

For a typical SQL Server 2012 named instance, the directory follows this structure:

```
C:\Program Files\Microsoft SQL Server\
MSSQL11.<InstanceName>\MSSQL\DATA
```

The relevant files are:

```
model.mdf
modellog.ldf
```

Before modifying these files:

1. Stop the SQL Server service.
2. Take a complete copy of the existing DATA directory.
3. Preserve the SQL Server ERRORLOG files.
4. Keep the original database files untouched for rollback or investigation.

### 4. Replacing the Model Database Files

In this case, the original `model` database files were suspected to be corrupted or inconsistent.

The default template files were located in the SQL Server installation directory:

```
C:\Program Files\Microsoft SQL Server\
MSSQL11.<InstanceName>\MSSQL\Binn\Templates
```

The following files were copied:

```
model.mdf
modellog.ldf
```

These files were then used to replace the existing `model` database files in the SQL Server DATA directory.

**Important:** Use a matching SQL Server installation version and a compatible MDF/LDF pair. Preserve the original files and understand that replacing `model` removes any custom objects or settings previously stored in it.

### 5. Encountering Error 5105 After Replacing the Files

After replacing the files, the SQL Server service still failed to start.

However, the error changed.

The ERRORLOG reported:

**Error 5105 – Compressed Database Files**

```
The file 'model.mdf' is compressed but does not reside
in a read-only database or filegroup.

The file 'modellog.ldf' is compressed but does not reside
in a read-only database or filegroup.

The file must be decompressed.
```

SQL Server also reported Error 945, indicating that the `model` database could not be opened.

The replacement files had NTFS compression enabled, which prevented SQL Server from opening them.

### 6. Resolving the NTFS Compression Issue

To resolve this issue, NTFS compression was removed from both replacement database files.

#### Step 1: Stop the SQL Server Service

Open Command Prompt as Administrator and execute:

```
NET STOP MSSQL$<InstanceName>
```

Replace `<InstanceName>` with the actual SQL Server instance name.

#### Step 2: Decompress the MDF File

Execute:

```
compact /u /q "C:\Program Files (x86)\Microsoft SQL Server\MSSQL11.<InstanceName>\MSSQL\DATA\model.mdf"
```

#### Step 3: Decompress the LDF File

Execute:

```
compact /u /q "C:\Program Files (x86)\Microsoft SQL Server\MSSQL11.<InstanceName>\MSSQL\DATA\modellog.ldf"
```

The `/u` parameter removes NTFS compression, while `/q` suppresses additional output.

#### Step 4: Verify File Compression Status

Run:

```
compact "C:\Program Files (x86)\Microsoft SQL Server\MSSQL11.<InstanceName>\MSSQL\DATA\model.mdf"

compact "C:\Program Files (x86)\Microsoft SQL Server\MSSQL11.<InstanceName>\MSSQL\DATA\modellog.ldf"
```

Verify that both files are no longer compressed.

### 7. Starting SQL Server and Verifying Recovery

After removing NTFS compression, start the SQL Server service:

```
NET START MSSQL$<InstanceName>
```

Alternatively, use PowerShell:

```
Start-Service 'MSSQL$<InstanceName>'
```

Check the service status:

```
Get-Service 'MSSQL$<InstanceName>' |
Format-List Name, Status, StartType
```

Once the service starts, connect through SQL Server Management Studio (SSMS) and execute:

```
SELECT
    name,
    state_desc,
    user_access_desc
FROM sys.databases
ORDER BY name;
```

Verify that the system databases and application databases are accessible.

For additional validation, run DBCC CHECKDB against important application databases:

```
DBCC CHECKDB ('YourDatabaseName')
WITH NO_INFOMSGS;
```

A successful service startup alone does not establish that every database is free from corruption. Database integrity and application connectivity should also be checked.

### 8. Understanding the Two Errors

During this recovery, two different errors were encountered.

| Error | Description                                              | Resolution                                                                |
| ----- | -------------------------------------------------------- | ------------------------------------------------------------------------- |
| 9003  | Invalid transaction log sequence in the `model` database | Replaced the problematic model database files with installation templates |
| 5105  | Replacement MDF/LDF files were NTFS-compressed           | Removed NTFS compression using `compact /u`                               |
| 945   | SQL Server could not open the `model` database           | Resolved after correcting the replacement file compression issue          |

### Conclusion

SQL Server startup failures caused by system database recovery problems can be challenging to troubleshoot, particularly when the SQL Server ERRORLOG reports transaction log validation errors.

In this case, the original Error 9003 was addressed by replacing the problematic `model` database files with default installation templates. A subsequent Error 5105 was resolved by removing NTFS compression from the replacement MDF and LDF files.

After these changes, the SQL Server service started successfully.

The key takeaway is to investigate SQL Server ERRORLOG entries carefully, preserve original system database files before recovery, use compatible replacement files, and ensure that SQL Server database files are not NTFS-compressed.

**Note:** Always maintain valid backups before modifying SQL Server system databases. Replacing the `model` database does not directly replace existing user databases, but custom objects and settings stored in the original `model` database will not be retained.
