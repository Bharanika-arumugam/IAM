## EXPERIMENT NO. 6 – LOGIN INTO AWS AND IMPLEMENT IDENTITY MANAGEMENT USING AMAZON IAM
## Name: Bharanika A S
## Reg no : 212224040048
## AIM

To create and configure IAM users and groups in AWS, assign permissions using IAM policies, enable console access, and verify role-based access to Amazon S3.

## REQUIREMENTS

- AWS Account
- Internet Connection
- Web Browser
- Amazon S3 Bucket

---

## PART A – ACCESS AWS IAM

### Step 1: Login to AWS Management Console

1. Open a web browser.
2. Go to the AWS Management Console.
3. Sign in using your AWS account credentials.
4. Search for **IAM** using the AWS search bar.
5. Select **IAM (Identity and Access Management)**.

**Screenshot 1 – AWS IAM Dashboard**
<img width="1870" height="1066" alt="6 1" src="https://github.com/user-attachments/assets/7b23665e-b0c1-423c-b522-cef5c6cb46ae" />




---

## PART B – CREATE AN IAM GROUP

### Step 2: Create an IAM Group

1. In the IAM dashboard, select **User groups** from the left menu.
2. Click **Create group**.
3. Enter the group name:

   `cloudSecurity_2026`

4. Do not add users at this stage.
5. Click **Create group**.

The IAM group `cloudSecurity_2026` is created.

**Screenshot 2 – IAM Group Creation**

<img width="1907" height="476" alt="6 2" src="https://github.com/user-attachments/assets/088cf527-eb31-4e50-8da0-76903f960d09" />


### Step 3: Attach an IAM Policy to the Group

1. Open the `cloudSecurity_2026` group.
2. Select the **Permissions** tab.
3. Click **Add permissions**.
4. Select **Attach policies directly**.
5. Search for:

   `AmazonS3ReadOnlyAccess`

6. Select the checkbox next to the policy.
7. Click **Next** and then **Add permissions**.

The group is now assigned read-only access to Amazon S3.

**Screenshot 3 – Attached IAM Policy**

<img width="1890" height="1097" alt="6 3" src="https://github.com/user-attachments/assets/65d96f94-3be5-433d-b844-aa5174bc0391" />


---

## PART C – CREATE AN IAM USER

### Step 4: Create an IAM User

1. From the IAM menu, select **Users**.
2. Click **Create user**.
3. Enter the username:

   `student-158`

4. Click **Next**.

**Screenshot 4 – IAM User Creation**

<img width="1887" height="706" alt="6 4" src="https://github.com/user-attachments/assets/b73c293e-38d4-41fb-993a-a06baf752e7c" />



### Step 5: Add the User to the IAM Group

1. On the Permissions page, select **Add user to group**.
2. Select the group:

   `cloudSecurity_2026`

3. Click **Next**.
4. Review the details.
5. Click **Create user**.

The user `student-158` is now a member of the `cloudSecurity_2026` group.

**Screenshot 5 – User Added to Group**

<img width="1772" height="772" alt="6 5" src="https://github.com/user-attachments/assets/90a782f3-fb99-4120-b70c-ec62f652aa9f" />


---

## PART D – VERIFY IAM PERMISSIONS

### Step 6: Verify User Permissions

1. Open **IAM → Users**.
2. Click `student-158`.
3. Open the **Permissions** tab.
4. Check whether the following policy is displayed:

   `AmazonS3ReadOnlyAccess`

5. Check the **Attached via** column.
6. Verify that the policy is attached through the group `cloudSecurity_2026`.

The permission structure is:

```text
student-158
     |
     v
cloudSecurity_2026
     |
     v
AmazonS3ReadOnlyAccess
     |
     v
Amazon S3 Read-only Access
```

**Screenshot 6 – User Permissions Verification**

<img width="1872" height="792" alt="6 6" src="https://github.com/user-attachments/assets/77bb0bcf-5561-4dff-83d9-9bcaa06f1be1" />



### Step 7: Enable Console Access

1. Open **IAM → Users → student-158**.
2. Select **Security credentials**.
3. Find **AWS Management Console access**.
4. Enable console access if it is disabled.
5. Create or reset the console password if required.
6. Complete the configuration.

Console access should show **Enabled**.

**Note:** Keep the password safe and do not share it with others.

**Screenshot 7 – Console Access Configuration**

<img width="1867" height="890" alt="6 7" src="https://github.com/user-attachments/assets/13c0b527-46e8-445c-b23b-d28faab1f5d5" />


---

## PART E – LOGIN AS IAM USER

### Step 8: Obtain the AWS Account ID

1. Open the AWS Management Console.
2. Click the account name in the top-right corner.
3. Find the **AWS Account ID**.
4. Copy the 12-digit account ID.

Use your own AWS account ID for this experiment.

**Screenshot 8 – AWS Account ID**

<img width="1887" height="1072" alt="6 8" src="https://github.com/user-attachments/assets/2b9c69c8-6b0f-4933-a525-c6f4894807f2" />


### Step 9: Login as the IAM User

1. Open a new browser window or Incognito window.
2. Visit the [AWS Sign-in Page](https://signin.aws.amazon.com/console).
3. Select **IAM user** login.
4. Enter your AWS Account ID.
5. Enter the IAM username:

   `student-158`

6. Enter the configured password.
7. Click **Sign in**.
8. Complete the password change if prompted.

The AWS Management Console should open under the IAM user `student-158`.

**Screenshot 9 – IAM User Login**

<img width="1912" height="1077" alt="6 9" src="https://github.com/user-attachments/assets/4ebecb32-d6e4-44f4-9a36-4696b9120d9e" />



---

## PART F – VERIFY AMAZON S3 ACCESS

### Step 10: Verify Amazon S3 Access

1. After logging in as `student-158`, search for **S3**.
2. Open Amazon S3.
3. Select **General purpose buckets**.
4. Check whether the previously created S3 bucket is visible.
5. Open the bucket.
6. Check whether you can view the bucket and its objects.

This confirms that the IAM policy provides S3 read access.

**Screenshot 10 – S3 Bucket Access**

<img width="1907" height="1090" alt="6 ten" src="https://github.com/user-attachments/assets/3dfd7ea9-9f8e-489e-b0a5-24eb99632cd0" />

<img width="1887" height="1016" alt="6 10" src="https://github.com/user-attachments/assets/078777ed-68c3-46c9-a580-2cf22a1133ee" />


### Step 11: Verify Least-Privilege Access

The user `student-158` has been assigned the policy:

`AmazonS3ReadOnlyAccess`

Therefore, the user can view S3 data but cannot upload, modify, or delete objects through this policy.

For testing:

1. Open the S3 bucket as `student-158`.
2. Check the available operations.
3. Do not delete any existing objects.
4. If testing an upload, use a harmless test file.
5. Attempt the upload.
6. Check whether AWS displays an **Access Denied** message.

**Important:** The S3 console may display an Upload button even when the user does not have permission. The actual permission check happens when AWS attempts the upload.

**Screenshot 11 – Access Denied Verification**
<img width="1871" height="980" alt="Screenshot 2026-12-09 095235" src="https://github.com/user-attachments/assets/645fc640-56f9-4a8a-90ee-6ef6c80a3863" />



---

## PART G – PERMISSION VERIFICATION TABLE

| Parameter | Configuration |
|---|---|
| IAM Group | cloudSecurity_2026 |
| IAM User | student-158 |
| Attached Policy | AmazonS3ReadOnlyAccess |
| Policy Attachment | Through IAM Group |
| Console Access | Enabled |
| S3 Read Access | Allowed |
| S3 Upload Access | Denied |
| S3 Delete Access | Denied |

---

## RESULT

Thus, Identity and Access Management (IAM) was implemented in AWS by creating an IAM group, assigning the `AmazonS3ReadOnlyAccess` policy, creating an IAM user, enabling console access, and adding the user to the group.

The user's permissions were checked through the IAM Permissions page. The experiment demonstrates how AWS IAM provides user management, group-based permissions, and read-only access control for Amazon S3.
