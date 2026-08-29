# IT 123 – Week 3 Lab Notes: User & Group Management

## Part 1: Guided Lab Configuration

### 1. User & Group Creation
- **User Created:** `student2`
- **Comment Added:** `Test account for Week 3 Lab`
- **Group Created:** `labusers`
- **Group Membership:** Added `student2` to `labusers`

```bash
sudo adduser student2
sudo usermod -c "Test account for Week 3 Lab" student2
sudo groupadd labusers
sudo usermod -aG labusers student2
2. Directory Permissions (/labdata)
Created directory /labdata

Assigned ownership to root:labusers

Set permissions to 770 (Read/Write/Execute for owner and group only)

sudo mkdir /labdata
sudo chown root:labusers /labdata
sudo chmod 770 /labdata

3. Verification & Troubleshooting
Allowed Access Test (770): Logged in as student2, accessed /labdata, and successfully created testfile.txt.

Restricted Access Test (750): Changed permissions to 750 (sudo chmod 750 /labdata). Attempted to create denied.txt as student2 and received Permission denied.

Verification Screenshots:
![Labdata Access Allowed](labdata_allowed.jpg)
![Labdata Access Denied](labdata_denied.jpg)

Part 2: University Lab Exercise

1. User & Group Setup
Faculty Account: User faculty2 assigned to group facultygrp

Student Account: User student4 assigned to group studentgrp

sudo adduser faculty2
sudo adduser student4
sudo groupadd facultygrp
sudo groupadd studentgrp
sudo usermod -aG facultygrp faculty2
sudo usermod -aG studentgrp student4

2. Shared Directories & Permissions
/facultydata: Owned by root:facultygrp, permissions 770 (Read/Write for faculty group only).

/studentdata: Owned by root:studentgrp, permissions 750 (Read-only for student group).

sudo mkdir /facultydata
sudo mkdir /studentdata
sudo chown root:facultygrp /facultydata
sudo chmod 770 /facultydata
sudo chown root:studentgrp /studentdata
sudo chmod 750 /studentdata
sudo touch /studentdata/sample_read.txt

Part 3: Verification & Test Logs

Test Case 1: Faculty User (faculty2)

Action 1: Create file in /facultydata

Expected Result: Allowed (Read/Write)

Actual Result: SUCCESS (faculty_file.txt created)

Action 2: Access /studentdata

Expected Result: Denied

Actual Result: DENIED (bash: cd: /studentdata: Permission denied)

Test Case 2: Student User (student4)
Action 1: Read directory contents in /studentdata

Expected Result: Allowed (Read)

Actual Result: SUCCESS (ls -la listed sample_read.txt)

Action 2: Create file in /studentdata

Expected Result: Denied

Actual Result: DENIED (touch: cannot touch 'student_write_test.txt': Permission denied)

Action 3: Access /facultydata

Expected Result: Denied

Actual Result: DENIED (bash: cd: /facultydata: Permission denied)

### Verification Screenshots:
![Permissions and Group Verification](permissions_check.jpg)
![Faculty2 Access Verification](faculty_test.jpg)
![Student4 Access Verification](student_test.jpg)