# AWS Services

- **IAM** Services
    - Service: **AWS IAM**
        
        ---
        
        # 1️⃣ One-Line Overview
        
        We will **create an IAM user, assign permissions, and test access using Console and CLI**.
        
        ---
        
        # 2️⃣ Steps (Console Practice — No Explanation)
        
        Step 1 — Login to AWS Console as **Root User**
        
        Step 2 — Search **IAM** in the AWS services search bar
        
        Step 3 — Open **IAM Dashboard**
        
        Step 4 — Click **Users** in the left menu
        
        Step 5 — Click **Create User**
        
        Step 6 — Enter username: `lab-user`
        
        Step 7 — Select **Provide user access to AWS Management Console**
        
        Step 8 — Choose **Custom password**
        
        Step 9 — Click **Next**
        
        Step 10 — Select **Attach policies directly**
        
        Step 11 — Choose policy **AdministratorAccess**
        
        Step 12 — Click **Next → Create User**
        
        Step 13 — Copy the **login URL**
        
        Step 14 — Sign out from root account
        
        Step 15 — Login using the new IAM user
        
        ---
        
        # 3️⃣ What Actually Happened Internally (Deep)
        
        When you created the user:
        
        1. AWS created a **new identity object inside the IAM service**.
        2. IAM stored the identity with:
            - User ID
            - ARN
            - Credentials metadata.
        3. AWS generated a **principal entity**.
        
        Example ARN format:
        
        ```
        arn:aws:iam::ACCOUNT_ID:user/lab-user
        ```
        
        1. The **AdministratorAccess policy** was attached.
        
        Policies are JSON documents that define permissions and actions allowed on AWS resources. ([AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies.html?utm_source=chatgpt.com))
        
        Example simplified policy structure:
        
        ```
        {
         "Effect": "Allow",
         "Action": "*",
         "Resource": "*"
        }
        ```
        
        1. When the user signs in:
        
        AWS performs **two security checks**
        
        Authentication
        
        → verifying identity.
        
        Authorization
        
        → checking permissions against policies.
        
        IAM is the service responsible for **controlling who can access AWS resources and what actions they can perform**. ([AWS Documentation](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html?utm_source=chatgpt.com))
        
        ---
        
        # 4️⃣ CLI Reproduction
        
        Now reproduce the user creation using CLI.
        
        ### Step 1 — Create IAM User
        
        ```bash
        aws iam create-user --user-name lab-user-cli
        ```
        
        This command creates a new IAM user in the AWS account. ([AWS Documentation](https://docs.aws.amazon.com/cli/latest/reference/iam/create-user.html?utm_source=chatgpt.com))
        
        ---
        
        ### Step 2 — Attach Admin Policy
        
        ```
        aws iam attach-user-policy \
        --user-name lab-user-cli \
        --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
        ```
        
        ---
        
        ### Step 3 — Create Login Password
        
        ```
        aws iam create-login-profile \
        --user-name lab-user-cli \
        --password TempPassword123!
        ```
        
        ---
        
        ### Step 4 — Verify User
        
        ```
        aws iam list-users
        ```
        
        ---
        
        # 5️⃣ Service Deep Dive
        
        Service: **AWS IAM (Identity and Access Management)**
        
        Purpose:
        
        Control **authentication and authorization** across AWS.
        
        IAM manages:
        
        - Users
        - Groups
        - Roles
        - Policies
        - Access Keys
        - MFA devices
        
        IAM acts as the **central security layer of AWS infrastructure**. ([AWS Documentation](https://docs.aws.amazon.com/cli/latest/reference/iam/?utm_source=chatgpt.com))
        
        ---
        
        ### IAM Core Components
        
        Users: Human identities.
        
        Groups: Collection of users.
        
        Roles: Temporary identities used by services.
        
        Policies: Permission documents written in JSON.
        
        Credentials: Passwords or access keys.
        
        ---
        
        # 6️⃣ Use Cases
        
        IAM is used for:
        
        1. Creating **admin users**
        2. Granting developers access to services
        3. Allowing EC2 instances to access S3
        4. Secure cross-account access
        5. Controlling API access
        6. Enforcing least-privilege permissions
        
        Example:
        
        Developer role → access S3 but not billing.
        
        ---
        
        # 7️⃣ Advanced Information / Assets
        
        ### IAM Global Service
        
        IAM is **global**, not region-based.
        
        Once created, users exist across all regions.
        
        ---
        
        ### Security Best Practices
        
        Never use **root user daily**.
        
        Always:
        
        - Create IAM admin user
        - Enable MFA
        - Apply least privilege
        
        ---
        
        ### IAM Limits
        
        Default limits:
        
        Users per account = **5000**
        
        Groups per account = **300**
        
        ---
        
        ### Pricing
        
        IAM is **completely free**.
        
        You only pay for the AWS services the users access.
        
        ---
        
        # Your Next Move
        
        Before we continue, do the **Console steps** first.
        
        After that tell me:
        
        - ✅ Done
        - ❌ Error (tell me where)
        
        Then we will continue with the **next IAM practice**, which will reveal **one of the most important IAM mechanics engineers must understand**:
        
        **IAM Roles vs IAM Users** (very critical for cloud jobs).
        
    - Service Focus: **IAM Roles**
        
        # 1️⃣ One-Line Overview
        
        We will **create an IAM Role and allow an EC2 instance to access S3 without storing credentials**.
        
        ---
        
        # 2️⃣ Steps (Console Practice — No Explanation)
        
        Step 1 — Open **IAM Console**
        
        Step 2 — Click **Roles**
        
        Step 3 — Click **Create Role**
        
        Step 4 — Select **AWS Service**
        
        Step 5 — Choose **EC2**
        
        Step 6 — Click **Next**
        
        Step 7 — Search policy **AmazonS3ReadOnlyAccess**
        
        Step 8 — Select the policy
        
        Step 9 — Click **Next**
        
        Step 10 — Role name: `EC2-S3-ReadRole`
        
        Step 11 — Click **Create Role**
        
        ---
        
        ### Attach Role to EC2
        
        Step 12 — Open **EC2 Console**
        
        Step 13 — Click **Instances**
        
        Step 14 — Select an existing instance (or launch one if none exists)
        
        Step 15 — Click **Actions → Security → Modify IAM Role**
        
        Step 16 — Select **EC2-S3-ReadRole**
        
        Step 17 — Click **Update IAM Role**
        
        ---
        
        # 3️⃣ What Actually Happened Internally (Deep)
        
        When you created the role:
        
        AWS created a **temporary identity mechanism**.
        
        Unlike IAM users:
        
        - Roles **do not have passwords**
        - Roles **do not have access keys**
        
        Instead, AWS uses **temporary credentials** generated through the **Security Token Service (STS)**.
        
        How it works internally:
        
        1. EC2 instance requests credentials from **Instance Metadata Service**.
        2. AWS verifies the **attached IAM role**.
        3. AWS STS generates **temporary credentials**.
        4. These credentials include:
        - Access Key
        - Secret Key
        - Session Token
        
        Example credential format:
        
        ```json
        {
         "AccessKeyId": "ASIAxxxx",
         "SecretAccessKey": "xxxxx",
         "Token": "xxxxx",
         "Expiration": "timestamp"
        }
        ```
        
        Temporary credentials automatically **expire and refresh**, making them safer than static credentials.
        
        IAM roles allow AWS services to **securely access other AWS services without embedding credentials in code**.
        
        ---
        
        # 4️⃣ CLI Reproduction
        
        ### Step 1 — Create Role
        
        ```bash
        aws iam create-role \
        --role-name EC2-S3-ReadRole-cli \
        --assume-role-policy-document file://trust-policy.json
        ```
        
        Example trust policy:
        
        ```json
        {
         "Version": "2012-10-17",
         "Statement": [
          {
           "Effect": "Allow",
           "Principal": {"Service": "ec2.amazonaws.com"},
           "Action": "sts:AssumeRole"
          }
         ]
        }
        ```
        
        ---
        
        ### Step 2 — Attach S3 Policy
        
        ```bash
        aws iam attach-role-policy \
        --role-name EC2-S3-ReadRole-cli \
        --policy-arn arn:aws:iam::aws:policy/AmazonS3ReadOnlyAccess
        ```
        
        ---
        
        ### Step 3 — Create Instance Profile
        
        ```bash
        aws iam create-instance-profile \
        --instance-profile-name EC2-S3-Profile
        ```
        
        ---
        
        ### Step 4 — Add Role to Profile
        
        ```bash
        aws iam add-role-to-instance-profile \
        --instance-profile-name EC2-S3-Profile \
        --role-name EC2-S3-ReadRole-cli
        ```
        
        ---
        
        # 5️⃣ Service Deep Dive
        
        IAM Roles are **temporary identities used by AWS services or external identities to access resources**.
        
        Main components:
        
        Trust Policy
        
        → Who can assume the role.
        
        Permission Policy
        
        → What actions the role can perform.
        
        Session Credentials
        
        → Temporary access tokens.
        
        ---
        
        ### Role Assumption Flow
        
        ```
        Service (EC2/Lambda/etc)
        
        ↓
        
        STS generates temporary credentials
        
        ↓
        
        Service uses credentials to access AWS resources
        ```
        
        ---
        
        # 6️⃣ Use Cases
        
        IAM roles are used for:
        
        - EC2 accessing S3
        - Lambda accessing DynamoDB
        - ECS containers accessing SQS
        - Cross-account access
        - Federated login (Google / Azure AD)
        
        Example:
        
        - EC2 server reading files from S3 bucket.
        
        ---
        
        # 7️⃣ Advanced Information / Assets
        
        ### Role vs User
        
        IAM User
        
        - Permanent credentials
        - For humans or long-term automation
        
        IAM Role
        
        - Temporary credentials
        - Used by AWS services
        
        ---
        
        ### Role Duration
        
        Default credential lifetime:
        
        **1 hour**
        
        Maximum:
        
        **12 hours**
        
        ---
        
        ### Instance Metadata Service (IMDS)
        
        EC2 retrieves credentials via:
        
        ```
        http://169.254.169.254
        ```
        
        This internal endpoint provides **temporary IAM credentials**.
        
        ---
        
        ### Security Advantage
        
        Roles eliminate:
        
        ❌ Hard-coded credentials
        
        ❌ Secret key leaks
        
        ❌ Long-term keys
        
        ---
        
        # Next IAM Vertical
        
        We will now move to a **very powerful IAM concept** used in large organizations:
        
        **IAM Policies (Custom Policy Creation)**
        
        You will learn:
        
        - JSON permission structure
        - Allow vs Deny mechanics
        - Resource scoping
        - Policy evaluation logic.
        
        Tell me when you're ready:
        
        **"Continue IAM"**
        
        and we proceed.
        
    - Service Focus: **IAM Custom Policies**
        
        ---
        
        # 1️⃣ One-Line Overview
        
        We will **create a custom IAM policy that allows only listing S3 buckets and attach it to a user**.
        
        ---
        
        # 2️⃣ Steps (Console Practice — No Explanation)
        
        Step 1 — Open **IAM Console**
        
        Step 2 — Click **Policies**
        
        Step 3 — Click **Create Policy**
        
        Step 4 — Select **JSON tab**
        
        Step 5 — Remove default JSON
        
        Step 6 — Paste custom policy JSON
        
        Step 7 — Click **Next**
        
        Step 8 — Policy name: `List-S3-Buckets-Only`
        
        Step 9 — Click **Create Policy**
        
        ---
        
        ### Attach Policy to User
        
        Step 10 — Click **Users**
        
        Step 11 — Select user `lab-user`
        
        Step 12 — Open **Permissions tab**
        
        Step 13 — Click **Add permissions**
        
        Step 14 — Select **Attach policies directly**
        
        Step 15 — Search `List-S3-Buckets-Only`
        
        Step 16 — Select policy
        
        Step 17 — Click **Add permissions**
        
        ![image.png](AWS%20Services/image.png)
        
        ---
        
        # 3️⃣ What Actually Happened Internally (Deep)
        
        IAM policies are **JSON documents that define permissions**.
        
        AWS evaluates these policies every time a request is made.
        
        When the user runs a command like:
        
        ```
        aws s3 ls
        ```
        
        AWS does the following internally:
        
        1. Receives API request.
        2. Identifies the **principal** (IAM user).
        3. Collects all policies attached to the user.
        4. Evaluates **Allow vs Deny rules**.
        5. Grants or denies the action.
        
        AWS policy evaluation follows this order:
        
        1️⃣ Explicit Deny
        
        2️⃣ Explicit Allow
        
        3️⃣ Default Deny
        
        Meaning:
        
        If a policy contains **Deny**, it overrides **Allow**.
        
        AWS policies define **which actions are allowed on which resources under specific conditions**, forming the core of AWS authorization control.
        
        ---
        
        # 4️⃣ CLI Reproduction
        
        ### Step 1 — Create Policy File
        
        Create file:
        
        ```
        policy.json
        ```
        
        Content:
        
        ```json
        {
         "Version": "2012-10-17",
         "Statement": [
          {
           "Effect": "Allow",
           "Action": "s3:ListAllMyBuckets",
           "Resource": "*"
          }
         ]
        }
        ```
        
        ---
        
        ### Step 2 — Create Policy
        
        ```bash
        aws iam create-policy \
        --policy-name List-S3-Buckets-Only-cli \
        --policy-document file://policy.json
        ```
        
        ---
        
        ### Step 3 — Attach Policy to User
        
        ```bash
        aws iam attach-user-policy \
        --user-name lab-user \
        --policy-arn arn:aws:iam::ACCOUNT_ID:policy/List-S3-Buckets-Only-cli
        ```
        
        ---
        
        ### Step 4 — Test Policy
        
        Run:
        
        ```bash
        aws s3 ls
        ```
        
        User will be able to **list buckets but not access objects**.
        
        ---
        
        # 5️⃣ Service Deep Dive
        
        IAM Policies consist of **five main components**.
        
        ### 1️⃣ Version
        
        Policy language version.
        
        Example:
        
        ```
        "Version": "2012-10-17"
        ```
        
        ---
        
        ### 2️⃣ Statement
        
        Defines the permission rule.
        
        ```
        "Statement": []
        ```
        
        ---
        
        ### 3️⃣ Effect
        
        Determines permission outcome.
        
        Options:
        
        - Allow
        - Deny
        
        ---
        
        ### 4️⃣ Action
        
        Specifies the AWS API operation allowed.
        
        Examples:
        
        ```
        s3:ListBucket
        ec2:StartInstances
        lambda:InvokeFunction
        ```
        
        ---
        
        ### 5️⃣ Resource
        
        Specifies which resource the action applies to.
        
        Example:
        
        ```
        arn:aws:s3:::my-bucket
        ```
        
        ---
        
        # 6️⃣ Use Cases
        
        Custom IAM policies are used for:
        
        - Fine-grained access control
        - Restricting developer permissions
        - Limiting service access
        - Enforcing security boundaries
        
        Examples:
        
        - Developer → Access only EC2.
        - Data engineer → Access only S3 + Athena.
        - DevOps → Access infrastructure services.
        
        ---
        
        # 7️⃣ Advanced Information / Assets
        
        ### Policy Types
        
        AWS has multiple policy types.
        
        Managed Policies → Created by AWS.
        
        Customer Managed Policies → Created by you.
        
        Inline Policies → Embedded inside user/role.
        
        ---
        
        ### Least Privilege Principle
        
        Always grant **minimum permissions required**.
        
        Example:
        
        Instead of:
        
        ```
        s3:*
        ```
        
        Use:
        
        ```
        s3:GetObject
        s3:ListBucket
        ```
        
        ---
        
        ### Policy Size Limits
        
        Maximum policy size: **6144 characters**
        
        ---
        
        ### Policy Evaluation Logic
        
        When multiple policies exist: AWS combines them.
        
        Final decision: Explicit Deny → Always wins.
        
        ---
        
        # IAM Section Status
        
        You have now practiced:
        
        ✔ IAM Users
        
        ✔ IAM Roles
        
        ✔ IAM Custom Policies
        
        This covers **the entire IAM foundation used in cloud engineering**.
        
        ---
        
- **S3** Services
    - Basic - Bucket & Object
        
        ---
        
        # 1️⃣ One-Line Overview
        
        We will **create an S3 bucket, upload a file, and access it using Console and CLI**.
        
        ---
        
        # 2️⃣ Steps (Console Practice — No Explanation)
        
        Step 1 — Open **S3 Console**
        
        Step 2 — Click **Create Bucket**
        
        Step 3 — Bucket name: `lab-s3-practice-<unique>`
        
        Step 4 — Select region (keep default)
        
        Step 5 — Leave **Block Public Access ON**
        
        Step 6 — Keep default encryption
        
        Step 7 — Click **Create Bucket**
        
        ### Upload Object
        
        Step 8 — Open the bucket
        
        Step 9 — Click **Upload**
        
        Step 10 — Select any small file from your system
        
        Step 11 — Click **Upload**
        
        ### Verify Object
        
        Step 12 — Open the uploaded file
        
        Step 13 — Copy **Object URL**
        
        ---
        
        # 3️⃣ What Actually Happened Internally (Deep)
        
        When you created the bucket:
        
        1. AWS created a **globally unique container** in the S3 service.
        2. Buckets exist in a **region**, but the namespace for bucket names is **global across AWS**.
        
        Example bucket ARN:
        
        ```
        arn:aws:s3:::lab-s3-practice
        ```
        
        1. When you uploaded the file:
        
        AWS stored it as an **object**.
        
        S3 object structure:
        
        ```
        Bucket
         └── Object
               ├── Key (filename)
               ├── Data
               └── Metadata
        ```
        
        Example object key:
        
        ```
        example.txt
        ```
        
        1. S3 internally stores objects in **multiple availability zones**, automatically replicating data for durability.
        
        S3 provides **99.999999999% durability (11 nines)** by replicating data across multiple facilities within a region.
        
        1. Because **Block Public Access** was enabled: AWS automatically denied public requests.
        
        ---
        
        # 4️⃣ CLI Reproduction
        
        ### Step 1 — Create Bucket
        
        ```
        aws s3 mb s3://lab-s3-cli-practice-unique
        ```
        
        ---
        
        ### Step 2 — Upload File
        
        ```
        aws s3 cp example.txt s3://lab-s3-cli-practice-unique/
        ```
        
        ---
        
        ### Step 3 — List Objects
        
        ```
        aws s3 ls s3://lab-s3-cli-practice-unique
        ```
        
        ---
        
        ### Step 4 — Download Object
        
        ```
        aws s3 cp s3://lab-s3-cli-practice-unique/example.txt .
        ```
        
        ---
        
        # 5️⃣ Service Deep Dive
        
        Amazon S3 is **AWS's object storage service** designed for storing large amounts of unstructured data.
        
        Data in S3 is organized into:
        
        - Buckets → containers for data
        - Objects → files stored inside buckets
        
        Each object has:
        
        - key (name)
        - value (data)
        - metadata
        
        S3 supports:
        
        - unlimited objects
        - objects up to **5 TB**
        
        ---
        
        ### Storage Classes
        
        S3 offers different storage tiers.
        
        - Standard → frequently accessed data
        - Standard-IA → infrequent access
        - One Zone-IA → cheaper, single AZ
        - Glacier → archival storage
        - Deep Archive → very low cost long-term storage
        
        ---
        
        # 6️⃣ Use Cases
        
        S3 is used for:
        
        - Static website hosting
        - Application asset storage
        - Backup and recovery
        - Data lakes
        - Log storage
        - Machine learning datasets
        
        Examples:
        
        - storing images for web apps
        - storing application backups
        - hosting static websites
        
        ---
        
        # 7️⃣ Advanced Information / Assets
        
        ### S3 Consistency Model
        
        S3 provides **strong read-after-write consistency**.
        
        Meaning:
        
        After uploading an object, any read request will immediately return the latest version.
        
        ---
        
        ### Versioning
        
        S3 can keep **multiple versions of an object**.
        
        Useful for:
        
        - rollback
        - accidental deletion protection
        
        ---
        
        ### Lifecycle Policies
        
        You can automatically move objects:
        
        ```
        S3 Standard
        ↓
        S3 IA
        ↓
        Glacier
        ↓
        Delete
        ```
        
        This helps reduce storage cost.
        
        ---
        
        ### Access Control Options
        
        S3 supports several access models:
        
        - IAM policies
        - Bucket policies
        - Access Control Lists (ACL)
        
        Best practice:
        
        Use **IAM policies or bucket policies**.
        
        ---
        
        ### Pricing Model
        
        S3 cost depends on:
        
        - Storage size (GB/month)
        - Number of requests
        - Data transfer
        
        Example charges:
        
        - PUT request
        - GET request
        - Data transfer out
        
        ---
        
        # Next S3 Vertical (Recommended)
        
        Next S3 practice should reveal **a powerful real-world feature**:
        
        **S3 Static Website Hosting**
        
        You will learn how to:
        
        - host a website from S3
        - configure bucket policies
        - enable public access safely
    - Static website hosting
        
        # 1️⃣ One-Line Overview
        
        We will **enable static website hosting on an S3 bucket and make the objects publicly accessible**.
        
        ---
        
        # 2️⃣ Steps (Console Practice — No Explanation)
        
        Step 1 — Open **S3 Console**
        
        Step 2 — Select your bucket `lab-s3-practice-<unique>`
        
        Step 3 — Open **Properties** tab
        
        Step 4 — Scroll to **Static website hosting**
        
        Step 5 — Click **Edit**
        
        Step 6 — Enable **Static Website Hosting**
        
        Step 7 — Hosting type: **Host a static website**
        
        Step 8 — Index document: `index.html`
        
        Step 9 — Click **Save**
        
        ---
        
        ### Create Website File
        
        Step 10 — Create file `index.html` locally
        
        Example:
        
        ```html
        <html>
        <h1>Hello from S3 Website</h1>
        </html>
        ```
        
        ---
        
        ### Upload File
        
        Step 11 — Open **Objects tab**
        
        Step 12 — Click **Upload**
        
        Step 13 — Upload `index.html`
        
        Step 14 — Click **Upload**
        
        ---
        
        ### Allow Public Access
        
        Step 15 — Go to **Permissions tab**
        
        Step 16 — Open **Block Public Access**
        
        Step 17 — Click **Edit**
        
        Step 18 — Disable **Block all public access**
        
        Step 19 — Save changes
        
        ---
        
        ### Add Bucket Policy
        
        Step 20 — Scroll to **Bucket Policy**
        
        Step 21 — Click **Edit**
        
        Step 22 — Paste policy
        
        ```
        {
         "Version":"2012-10-17",
         "Statement":[{
           "Effect":"Allow",
           "Principal":"*",
           "Action":"s3:GetObject",
           "Resource":"arn:aws:s3:::YOUR_BUCKET_NAME/*"
         }]
        }
        ```
        
        Step 23 — Save policy
        
        ---
        
        ### Test Website
        
        Step 24 — Go to **Properties → Static Website Hosting**
        
        Step 25 — Copy **Website Endpoint URL**
        
        Step 26 — Open it in browser
        
        ---
        
        # 3️⃣ What Actually Happened Internally (Deep)
        
        When static website hosting was enabled:
        
        1. AWS activated **S3 website endpoint service**.
        
        This endpoint is different from the normal S3 API endpoint.
        
        Example formats:
        
        Normal API endpoint
        
        ```
        https://bucket.s3.amazonaws.com
        ```
        
        Website endpoint
        
        ```
        http://bucket.s3-website-region.amazonaws.com
        ```
        
        ---
        
        2️⃣ When the browser requests:
        
        ```
        GET /index.html
        ```
        
        S3 performs the following:
        
        - resolves bucket
        - checks bucket policy
        - retrieves object
        - returns HTTP response
        
        ---
        
        3️⃣ S3 behaves like a **simple HTTP web server**.
        
        It supports:
        
        - HTML
        - CSS
        - JavaScript
        - images
        - static assets
        
        But **no server-side code**.
        
        ---
        
        4️⃣ Public access works because of the **bucket policy**.
        
        Policy rule:
        
        ```
        Principal: *
        ```
        
        means:
        
        any user on the internet can request the object.
        
        ---
        
        5️⃣ S3 verifies the request using **IAM authorization engine** before returning the object.
        
        ---
        
        # 4️⃣ CLI Reproduction
        
        ### Upload Website File
        
        ```
        aws s3 cp index.html s3://lab-s3-cli-practice-unique/
        ```
        
        ---
        
        ### Enable Website Hosting
        
        ```
        aws s3 website s3://lab-s3-cli-practice-unique/ \
        --index-document index.html
        ```
        
        ---
        
        ### Apply Bucket Policy
        
        Create file `bucket-policy.json`
        
        ```
        {
         "Version":"2012-10-17",
         "Statement":[{
           "Effect":"Allow",
           "Principal":"*",
           "Action":"s3:GetObject",
           "Resource":"arn:aws:s3:::lab-s3-cli-practice-unique/*"
         }]
        }
        ```
        
        Apply policy
        
        ```
        aws s3api put-bucket-policy \
        --bucket lab-s3-cli-practice-unique \
        --policy file://bucket-policy.json
        ```
        
        ---
        
        # 5️⃣ Service Deep Dive
        
        S3 static hosting turns a bucket into a **simple web hosting service**.
        
        It serves files over HTTP.
        
        Typical structure:
        
        ```
        Bucket
         ├── index.html
         ├── style.css
         ├── script.js
         └── images/
        ```
        
        When a request arrives:
        
        ```
        GET /
        ```
        
        S3 automatically serves **index.html**.
        
        ---
        
        ### Supported Features
        
        - Custom error pages
        - Index document routing
        - HTTP hosting
        - Custom domain (via DNS)
        
        ---
        
        ### Limitations
        
        - No backend execution
        - No databases
        - No server logic
        - Only **static content**.
        
        ---
        
        # 6️⃣ Use Cases
        
        S3 static hosting is commonly used for:
        
        - Personal websites
        - Portfolio pages
        - Documentation websites
        - Landing pages
        - Single-page applications (React/Vue/Angular)
        
        Example:
        
        ```
        React build → upload to S3 → serve website
        ```
        
        ---
        
        # 7️⃣ Advanced Information / Assets
        
        ### S3 + CloudFront Architecture
        
        Most production setups use:
        
        ```
        S3
        
        ↓
        
        CloudFront CDN
        
        ↓
        
        Users
        ```
        
        Benefits:
        
        - faster delivery
        - HTTPS support
        - global caching
        
        ---
        
        ### Security Risk
        
        Public bucket policies can accidentally expose data.
        
        AWS provides:
        
        **Block Public Access**
        
        to prevent this.
        
        ---
        
        ### Website Endpoint Limitation
        
        S3 website endpoint supports **HTTP only**, not HTTPS.
        
        HTTPS requires:
        
        ```
        CloudFront + S3
        ```
        
        ---
        
        ### Cost
        
        Static hosting cost comes from:
        
        - Storage (GB/month)
        - GET requests
        - Data transfer out
        
        Usually **very cheap**.
        
        ---
        
        # Next S3 Vertical (Recommended)
        
        Next feature reveals **how real production systems manage data safely**.
        
        **S3 Versioning**
        
        This introduces:
        
        - object history
        - rollback
        - deletion protection
        - lifecycle management
    - S3 Versioning
        
        # 1️⃣ One-Line Overview
        
        We will **enable versioning in an S3 bucket and observe how multiple versions of the same object are stored and managed**.
        
        ---
        
        # 2️⃣ Steps (Console Practice — No Explanation)
        
        Step 1 — Open **S3 Console**
        
        Step 2 — Select your bucket `lab-s3-practice-<unique>`
        
        Step 3 — Go to **Properties tab**
        
        Step 4 — Scroll to **Bucket Versioning**
        
        Step 5 — Click **Edit**
        
        Step 6 — Enable **Versioning**
        
        Step 7 — Click **Save**
        
        ---
        
        ### Upload Multiple Versions
        
        Step 8 — Go to **Objects tab**
        
        Step 9 — Upload `index.html` again (modify content slightly before upload)
        
        Step 10 — Upload same file again with different content
        
        ---
        
        ### View Versions
        
        Step 11 — Click **Show versions toggle**
        
        Step 12 — Observe multiple versions of `index.html`
        
        ---
        
        ### Delete Object
        
        Step 13 — Select object
        
        Step 14 — Click **Delete**
        
        ---
        
        ### Check Versions After Delete
        
        Step 15 — Enable **Show versions**
        
        Step 16 — Observe **Delete Marker**
        
        ---
        
        # 3️⃣ What Actually Happened Internally (Deep)
        
        When versioning was enabled:
        
        1. S3 started assigning a **unique version ID** to every object.
        
        Example:
        
        ```
        VersionId: 3HL4kqtJlcpXrof3
        ```
        
        ---
        
        2️⃣ When you uploaded the same file again:
        
        S3 **did not overwrite the existing object**.
        
        Instead:
        
        - It created a **new version**
        - The latest version becomes the **current version**
        
        ---
        
        3️⃣ When you deleted the object:
        
        S3 **did not remove actual data**.
        
        Instead, it created a:
        
        → **Delete Marker**
        
        Structure now:
        
        ```
        index.html
         ├── Version 1 (old)
         ├── Version 2 (new)
         └── Delete Marker (current)
        ```
        
        ---
        
        4️⃣ When accessing the object:
        
        - S3 returns the **latest version**
        - If latest is delete marker → object appears deleted
        
        ---
        
        5️⃣ Data durability behavior:
        
        All versions are stored with same durability:
        
        **99.999999999% (11 nines)**
        
        ---
        
        # 4️⃣ CLI Reproduction
        
        ### Enable Versioning
        
        ```bash
        aws s3api put-bucket-versioning \
        --bucket lab-s3-cli-practice-unique \
        --versioning-configuration Status=Enabled
        ```
        
        ---
        
        ### Upload File Multiple Times
        
        ```bash
        aws s3 cp index.html s3://lab-s3-cli-practice-unique/
        ```
        
        (run multiple times with different content)
        
        ---
        
        ### List Object Versions
        
        ```bash
        aws s3api list-object-versions \
        --bucket lab-s3-cli-practice-unique
        ```
        
        ---
        
        ### Delete Object
        
        ```bash
        aws s3 rm s3://lab-s3-cli-practice-unique/index.html
        ```
        
        ---
        
        # 5️⃣ Service Deep Dive
        
        Versioning transforms S3 into a **version-controlled storage system**.
        
        Every object becomes:
        
        - immutable (old versions remain)
        - traceable (history preserved)
        
        ---
        
        ### Object States
        
        - Current version → latest version
        - Previous versions → historical copies
        - Delete marker → logical deletion
        
        ---
        
        ### Restore Mechanism
        
        To restore:
        
        - delete delete-marker
            
            or
            
        - copy old version as latest
        
        ---
        
        # 6️⃣ Use Cases
        
        Versioning is used for:
        
        - Accidental deletion recovery
        - Rollback of application files
        - Backup version tracking
        - Audit and compliance
        - Data recovery systems
        
        Example:
        
        ```
        Deploy website → bug → revert to previous version instantly.
        ```
        
        ---
        
        # 7️⃣ Advanced Information / Assets
        
        ### Versioning Cost Impact
        
        You pay for:
        
        ALL versions stored
        
        Example:
        
        1 file → 10 versions
        
        → charged as 10 files
        
        ---
        
        ### Lifecycle Integration
        
        Versioning works with lifecycle rules:
        
        Example:
        
        ```
        Old versions → Glacier → Delete after 90 days
        ```
        
        ---
        
        ### MFA Delete (Advanced)
        
        You can require **MFA to delete versions**.
        
        Adds extra protection.
        
        ---
        
        ### Replication Support
        
        Versioning enables:
        
        Cross-region replication
        
        Used in:
        
        - disaster recovery
        - backup strategies
        
        ---
        
        ### Important Behavior
        
        You cannot fully disable versioning.
        
        Only:
        
        ```
        Enabled → Suspended
        ```
        
        ---
        
        # S3 Status So Far
        
        You have covered:
        
        ✔ Bucket + Object basics
        
        ✔ Static website hosting
        
        ✔ Versioning
        
        You now understand:
        
        - storage model
        - public access
        - object lifecycle behavior
        
        ---
        
        # Next S3 Vertical (Critical)
        
        Next feature is **very important for real systems**:
        
        👉 **S3 Lifecycle Policies**
        
        This will teach:
        
        - automatic cost optimization
        - storage tier transitions
        - data retention strategies
    - S3 Lifecycle Policies
        
        # 1️⃣ One-Line Overview
        
        We will **create an S3 lifecycle policy to automatically move objects to cheaper storage and delete old versions**.
        
        ---
        
        # 2️⃣ Steps (Console Practice — No Explanation)
        
        Step 1 — Open **S3 Console**
        
        Step 2 — Select your bucket `lab-s3-practice-<unique>`
        
        Step 3 — Go to **Management tab**
        
        Step 4 — Scroll to **Lifecycle rules**
        
        Step 5 — Click **Create lifecycle rule**
        
        Step 6 — Rule name: `move-to-ia-and-delete`
        
        Step 7 — Apply to: **All objects in bucket**
        
        Step 8 — Click **Next**
        
        ---
        
        ### Configure Transitions
        
        Step 9 — Enable **Transition current versions**
        
        Step 10 — Move to **Standard-IA after 30 days**
        
        ---
        
        ### Configure Version Cleanup
        
        Step 11 — Enable **Expire current versions**
        
        Step 12 — Set expiration: **60 days**
        
        Step 13 — Enable **Delete expired object delete markers**
        
        ---
        
        Step 14 — Click **Next → Create rule**
        
        ---
        
        # 3️⃣ What Actually Happened Internally (Deep)
        
        When you created the lifecycle rule:
        
        1. AWS stored a **lifecycle configuration policy** attached to the bucket.
        2. S3 runs an internal **background lifecycle engine**.
        
        This engine periodically scans:
        
        - object metadata
        - creation timestamps
        - version information
        
        ---
        
        3️⃣ For each object:
        
        S3 evaluates:
        
        ```
        Current time - object creation time
        ```
        
        If condition matches:
        
        → action is triggered.
        
        ---
        
        4️⃣ Transition behavior:
        
        Object moves from:
        
        ```
        S3 Standard → S3 Standard-IA
        ```
        
        Internally:
        
        - data is copied to a different storage class
        - metadata is updated
        - billing model changes
        
        ---
        
        5️⃣ Expiration behavior:
        
        When object reaches 60 days:
        
        - S3 marks object for deletion
        - removes object (or version) permanently
        
        ---
        
        6️⃣ For versioned buckets:
        
        Lifecycle also manages:
        
        - old versions
        - delete markers
        
        ---
        
        7️⃣ Important:
        
        These operations are **asynchronous**.
        
        They do not happen exactly at the time boundary but within a processing window.
        
        ---
        
        # 4️⃣ CLI Reproduction
        
        ### Step 1 — Create Lifecycle Policy File
        
        Create `lifecycle.json`
        
        ```json
        {
         "Rules": [
          {
           "ID": "move-to-ia-and-delete",
           "Status": "Enabled",
           "Filter": { "Prefix": "" },
           "Transitions": [
            {
             "Days": 30,
             "StorageClass": "STANDARD_IA"
            }
           ],
           "Expiration": {
             "Days": 60
           }
          }
         ]
        }
        ```
        
        ---
        
        ### Step 2 — Apply Lifecycle Policy
        
        ```bash
        aws s3api put-bucket-lifecycle-configuration \
        --bucket lab-s3-cli-practice-unique \
        --lifecycle-configuration file://lifecycle.json
        ```
        
        ---
        
        ### Step 3 — Verify Policy
        
        ```bash
        aws s3api get-bucket-lifecycle-configuration \
        --bucket lab-s3-cli-practice-unique
        ```
        
        ---
        
        # 5️⃣ Service Deep Dive
        
        Lifecycle policies allow **automatic management of object lifecycle**.
        
        They define:
        
        - when to transition objects
        - when to delete objects
        - how to manage versions
        
        ---
        
        ### Lifecycle Actions
        
        - Transition → move to cheaper storage
        - Expiration → delete object
        - Noncurrent version expiration → clean old versions
        - Abort incomplete uploads → remove failed uploads
        
        ---
        
        ### Storage Flow Example
        
        ```
        Day 0   → S3 Standard
        Day 30  → Standard-IA
        Day 60  → Deleted
        ```
        
        ---
        
        # 6️⃣ Use Cases
        
        Lifecycle policies are used for:
        
        - Cost optimization
        - Backup retention policies
        - Log management
        - Compliance data cleanup
        - Archival systems
        
        Example:
        
        Logs stored → move to Glacier → delete after 1 year
        
        ---
        
        # 7️⃣ Advanced Information / Assets
        
        ### Cost Optimization Impact
        
        Lifecycle is one of the **biggest cost-saving features in AWS**.
        
        Example:
        
        - S3 Standard → expensive
        - Glacier → very cheap
        
        ---
        
        ### Glacier Transition
        
        You can move data to:
        
        S3 Glacier
        
        S3 Glacier Deep Archive
        
        Used for:
        
        - long-term backups
        - compliance storage
        
        ---
        
        ### Minimum Storage Duration
        
        Some storage classes have minimum duration:
        
        - Standard-IA → 30 days
        - Glacier → 90 days
        - Deleting early still incurs cost.
        
        ---
        
        ### Versioning + Lifecycle
        
        Powerful combination:
        
        - keep history
        - automatically clean old versions
        
        ---
        
        ### Real-World Pattern
        
        ```
        Active data → S3 Standard
        Old data → IA
        Archive → Glacier
        Cleanup → Delete
        ```
        
        ---
        
        # S3 Status So Far
        
        You now understand:
        
        ✔ Storage basics
        
        ✔ Website hosting
        
        ✔ Versioning
        
        ✔ Lifecycle automation
        
        You are now reaching **production-level S3 understanding**.
        
        ---
        
        # Next S3 Vertical (Very Important)
        
        Next feature unlocks **real-world integration capability**:
        
        👉 **S3 Event Notifications**
        
        This connects S3 to:
        
        - AWS Lambda
        - Amazon SQS
        - Amazon SNS
        
        This is where S3 becomes part of **event-driven architecture**.
        
    - **S3 Event Notifications**
        
        # 1️⃣ One-Line Overview
        
        We will **configure S3 Event Notifications to trigger a Lambda function when a file is uploaded**.
        
        ---
        
        # 2️⃣ Steps (Console Practice — No Explanation)
        
        ## Create Lambda Function
        
        Step 1 — Open **Lambda Console**
        
        Step 2 — Click **Create function**
        
        Step 3 — Choose **Author from scratch**
        
        Step 4 — Function name: `s3-trigger-lambda`
        
        Step 5 — Runtime: **Python 3.x**
        
        Step 6 — Execution role: **Create new role with basic permissions**
        
        Step 7 — Click **Create function**
        
        ---
        
        ### Add Code
        
        Step 8 — Replace code with:
        
        ```python
        def lambda_handler(event, context):
            print("S3 Event Triggered")
            print(event)
            return "Done"
        ```
        
        Step 9 — Click **Deploy**
        
        ---
        
        ## Configure S3 Event
        
        Step 10 — Open **S3 Console**
        
        Step 11 — Select your bucket
        
        Step 12 — Go to **Properties tab**
        
        Step 13 — Scroll to **Event notifications**
        
        Step 14 — Click **Create event notification**
        
        Step 15 — Name: `upload-trigger`
        
        Step 16 — Event type: **All object create events**
        
        Step 17 — Destination: **Lambda function**
        
        Step 18 — Select `s3-trigger-lambda`
        
        Step 19 — Click **Save**
        
        ---
        
        ## Test Event
        
        Step 20 — Upload any file to the bucket
        
        Step 21 — Open **Lambda → Monitor → Logs**
        
        Step 22 — View **CloudWatch logs**
        
        ---
        
        # 3️⃣ What Actually Happened Internally (Deep)
        
        When you configured event notification:
        
        1. S3 stored an **event configuration rule** inside the bucket metadata.
        
        ---
        
        2️⃣ When an object is uploaded:
        
        S3 generates an **event object**.
        
        Example event:
        
        ```json
        {
         "Records": [
          {
           "eventName": "ObjectCreated:Put",
           "s3": {
             "bucket": {"name": "lab-bucket"},
             "object": {"key": "file.txt"}
           }
          }
         ]
        }
        ```
        
        ---
        
        3️⃣ S3 sends this event to:
        
        → **Lambda service endpoint**
        
        ---
        
        4️⃣ Lambda receives the event:
        
        - starts execution environment
        - runs your function
        - passes event as input
        
        ---
        
        5️⃣ Lambda logs output to:
        
        → **CloudWatch Logs**
        
        ---
        
        6️⃣ Permission Flow
        
        S3 needs permission to invoke Lambda.
        
        AWS automatically adds:
        
        ```
        S3 → Lambda invoke permission
        ```
        
        ---
        
        7️⃣ Entire Flow
        
        ```
        File Upload → S3 Event → Lambda Trigger → Execution → Logs
        ```
        
        This is a **fully event-driven workflow**.
        
        ---
        
        # 4️⃣ CLI Reproduction
        
        ### Step 1 — Create Lambda (basic)
        
        ```bash
        aws lambda create-function \
        --function-name s3-trigger-lambda-cli \
        --runtime python3.9 \
        --role <IAM_ROLE_ARN> \
        --handler lambda_function.lambda_handler \
        --zip-file fileb://function.zip
        ```
        
        ---
        
        ### Step 2 — Add Permission for S3
        
        ```bash
        aws lambda add-permission \
        --function-name s3-trigger-lambda-cli \
        --statement-id s3invoke \
        --action lambda:InvokeFunction \
        --principal s3.amazonaws.com \
        --source-arn arn:aws:s3:::lab-s3-cli-practice-unique
        ```
        
        ---
        
        ### Step 3 — Configure S3 Notification
        
        Create `notification.json`
        
        ```json
        {
         "LambdaFunctionConfigurations": [
          {
           "LambdaFunctionArn": "LAMBDA_ARN",
           "Events": ["s3:ObjectCreated:*"]
          }
         ]
        }
        ```
        
        Apply:
        
        ```bash
        aws s3api put-bucket-notification-configuration \
        --bucket lab-s3-cli-practice-unique \
        --notification-configuration file://notification.json
        ```
        
        ---
        
        # 5️⃣ Service Deep Dive
        
        S3 Event Notifications allow S3 to **emit events when changes occur**.
        
        Supported destinations:
        
        - Lambda
        - SQS
        - SNS
        
        ---
        
        ### Event Types
        
        - ObjectCreated
        - ObjectRemoved
        - Restore events
        - Replication events
        
        ---
        
        ### Event Structure
        
        Contains:
        
        - event name
        - bucket name
        - object key
        - timestamp
        
        ---
        
        # 6️⃣ Use Cases
        
        S3 event notifications are used for:
        
        - Image processing
        - Log processing
        - Data pipelines
        - File validation
        - ETL workflows
        
        Example:
        
        Upload image → Lambda resizes → store processed image.
        
        ---
        
        # 7️⃣ Advanced Information / Assets
        
        ### Event Filtering
        
        You can filter events by:
        
        ```
        Prefix → images/
        Suffix → .jpg
        ```
        
        ---
        
        ### At-Least-Once Delivery
        
        Events may be delivered:
        
        - more than once
        - out of order
        
        Your system must handle duplicates.
        
        ---
        
        ### Integration Pattern
        
        ```
        S3 → Lambda → DynamoDB
        S3 → SQS → EC2 workers
        S3 → SNS → multiple services
        ```
        
        ---
        
        ### Scaling Behavior
        
        - S3 generates events automatically
        - Lambda scales automatically
        - No infrastructure needed
        
        ---
        
        ### Cost Model
        
        You pay for:
        
        - Lambda execution time
        - Requests
        - S3 PUT events
        
        ---
        
        # S3 Mastery Status
        
        You have now covered:
        
        ✔ Bucket basics
        
        ✔ Static hosting
        
        ✔ Versioning
        
        ✔ Lifecycle policies
        
        ✔ Event-driven integration
        
        This is **very strong S3 knowledge (real-world level)**.
        
        ---
        
        # Next Move
        
        - Encryption with AWS Key Management Service
        - Access control deep dive
        - Pre-signed URLs
        
        ---
        
    - **Encryption on S3 objects**
        
        # 1️⃣ One-Line Overview
        
        We will **enable encryption on S3 objects using AWS-managed keys and understand how data is secured at rest**.
        
        ---
        
        # 2️⃣ Steps (Console Practice — No Explanation)
        
        Step 1 — Open **S3 Console**
        
        Step 2 — Select your bucket `lab-s3-practice-<unique>`
        
        Step 3 — Go to **Properties tab**
        
        Step 4 — Scroll to **Default encryption**
        
        Step 5 — Click **Edit**
        
        Step 6 — Enable **Server-side encryption**
        
        Step 7 — Choose **SSE-S3 (Amazon S3 managed keys)**
        
        Step 8 — Click **Save changes**
        
        ---
        
        ### Upload New Object
        
        Step 9 — Go to **Objects tab**
        
        Step 10 — Upload a new file
        
        ---
        
        ### Verify Encryption
        
        Step 11 — Click uploaded object
        
        Step 12 — Check **Encryption** field
        
        ---
        
        # 3️⃣ What Actually Happened Internally (Deep)
        
        When encryption was enabled:
        
        1. S3 automatically applies **encryption at rest** to all new objects.
        
        ---
        
        2️⃣ During upload:
        
        ```
        Client → S3 → Encrypt → Store
        ```
        
        ---
        
        3️⃣ S3 uses:
        
        → **AES-256 encryption algorithm**
        
        ---
        
        4️⃣ Encryption process:
        
        - Data is encrypted before being written to disk
        - Encryption keys are managed internally by S3
        
        ---
        
        5️⃣ Storage behavior:
        
        ```
        Plain Data → Encrypted Data → Stored in multiple AZs
        ```
        
        ---
        
        6️⃣ When retrieving object:
        
        ```
        Encrypted Data → Decrypt → Send to client
        ```
        
        ---
        
        7️⃣ You never see encryption keys.
        
        All encryption/decryption is handled **transparently by AWS**.
        
        ---
        
        # 4️⃣ CLI Reproduction
        
        ### Upload Object with Encryption
        
        ```bash
        aws s3 cp file.txt s3://lab-s3-cli-practice-unique/ \
        --sse AES256
        ```
        
        ---
        
        ### Verify Encryption
        
        ```bash
        aws s3api head-object \
        --bucket lab-s3-cli-practice-unique \
        --key file.txt
        ```
        
        Look for:
        
        ```
        ServerSideEncryption: AES256
        ```
        
        ---
        
        # 5️⃣ Service Deep Dive
        
        S3 supports multiple encryption methods.
        
        ---
        
        ### 1️⃣ SSE-S3 (Default)
        
        - Managed by S3
        - No user involvement
        - Uses AES-256
        
        ---
        
        ### 2️⃣ SSE-KMS
        
        Uses:
        
        → AWS Key Management Service
        
        - More control over keys
        - Audit logs
        - Fine-grained permissions
        
        ---
        
        ### 3️⃣ SSE-C
        
        - Customer provides keys
        - Rarely used
        
        ---
        
        # 6️⃣ Use Cases
        
        Encryption is used for:
        
        - Sensitive data storage
        - Compliance requirements
        - Secure backups
        - Financial data
        - User data protection
        
        Example:
        
        Store user documents → encrypted automatically.
        
        ---
        
        # 7️⃣ Advanced Information / Assets
        
        ### Encryption Scope
        
        Encryption applies to:
        
        - object data
        - metadata (partially)
        
        ---
        
        ### Default Encryption Behavior
        
        Only applies to:
        
        ✔ New objects
        
        ❌ Existing objects (must re-upload)
        
        ---
        
        ### KMS Integration
        
        With SSE-KMS:
        
        - you control keys
        - can restrict access by role
        - track usage via logs
        
        ---
        
        ### Performance Impact
        
        Encryption has **minimal performance impact**.
        
        Handled by AWS infrastructure.
        
        ---
        
        ### Cost
        
        - SSE-S3 → free
        - SSE-KMS → extra cost per request
        
        ---
        
        # S3 Status So Far
        
        You now understand:
        
        ✔ Storage
        
        ✔ Hosting
        
        ✔ Versioning
        
        ✔ Lifecycle
        
        ✔ Event-driven workflows
        
        ✔ Encryption
        
        You now have **near production-level S3 understanding**.
        
        ---
        
        # Final S3 Vertical (Very Important)
        
        Next topic is **used heavily in real systems**:
        
        👉 **Pre-Signed URLs**
        
        This enables:
        
        - secure temporary access
        - file upload/download without exposing credentials
        - used in almost every backend system
    - **Pre-signed URL** to securely upload/download an S3 object
        
        # 1️⃣ One-Line Overview
        
        We will **generate a pre-signed URL to securely upload/download an S3 object without exposing AWS credentials**.
        
        ---
        
        # 2️⃣ Steps (Console + CLI Practice — No Explanation)
        
        ### Upload File (if not already present)
        
        Step 1 — Open **S3 Console**
        
        Step 2 — Go to your bucket
        
        Step 3 — Upload a file (e.g., `private.txt`)
        
        ---
        
        ### Generate Pre-Signed URL (CLI)
        
        Step 4 — Run:
        
        ```bash
        aws s3 presign s3://lab-s3-cli-practice-unique/private.txt --expires-in 300
        ```
        
        ---
        
        ### Use URL
        
        Step 5 — Copy generated URL
        
        Step 6 — Open it in browser
        
        Step 7 — Access/download file
        
        ---
        
        # 3️⃣ What Actually Happened Internally (Deep)
        
        When you generated the pre-signed URL:
        
        1. AWS CLI created a **signed HTTP request**.
        
        ---
        
        2️⃣ The URL contains:
        
        - Access Key ID
        - Signature
        - Expiration timestamp
        
        Example structure:
        
        ```
        https://bucket.s3.amazonaws.com/file.txt?
        X-Amz-Algorithm=AWS4-HMAC-SHA256
        &X-Amz-Credential=...
        &X-Amz-Signature=...
        &X-Amz-Expires=300
        ```
        
        ---
        
        3️⃣ Signature is created using:
        
        → your **IAM credentials + secret key**
        
        ---
        
        4️⃣ When someone opens the URL:
        
        - Request goes to S3
        - S3 verifies signature
        - Checks expiration
        - Grants temporary access
        
        ---
        
        5️⃣ Important:
        
        No authentication required by user.
        
        Access is granted because:
        
        → **request is pre-authorized**
        
        ---
        
        6️⃣ After expiration:
        
        - URL becomes invalid
        - Access is denied
        
        ---
        
        # 4️⃣ CLI Reproduction
        
        ### Generate Pre-Signed Download URL
        
        ```bash
        aws s3 presign s3://lab-s3-cli-practice-unique/private.txt --expires-in 300
        ```
        
        ---
        
        ### Generate Upload URL (Advanced)
        
        ```bash
        aws s3 presign s3://lab-s3-cli-practice-unique/upload.txt \
        --expires-in 300 \
        --region <your-region>
        ```
        
        ---
        
        # 5️⃣ Service Deep Dive
        
        Pre-signed URLs allow **temporary, secure access to S3 objects**.
        
        They use:
        
        - AWS Signature Version 4
        - Time-limited authentication
        
        ---
        
        ### Key Properties
        
        - Time-bound access
        - Permission-bound
        - Secure sharing
        - No credential exposure
        
        ---
        
        ### Access Scope
        
        Depends on:
        
        - IAM user/role generating URL
        - Permissions attached
        
        ---
        
        # 6️⃣ Use Cases
        
        Pre-signed URLs are used for:
        
        - Secure file downloads
        - Temporary file sharing
        - Uploading files from frontend apps
        - Media delivery systems
        - Private content access
        
        ---
        
        ### Real Example
        
        ```
        Frontend → request upload URL → backend generates URL → frontend uploads directly to S3
        ```
        
        ---
        
        # 7️⃣ Advanced Information / Assets
        
        ### Security Model
        
        Access is limited by:
        
        - time (expiration)
        - permissions (IAM policy)
        
        ---
        
        ### Expiration Limits
        
        Maximum expiration:
        
        **7 days**
        
        ---
        
        ### Upload Pattern (Important)
        
        Used in:
        
        ```
        User uploads file → backend generates URL → direct upload to S3
        ```
        
        No server storage required.
        
        ---
        
        ### Risk
        
        If URL is leaked:
        
        - anyone can access until expiration
        
        ---
        
        ### Integration Pattern
        
        ```
        App → API → generate URL → user → S3
        ```
        
        ---
        
        # S3 Mastery Completed ✅
        
        You now have **complete practical coverage of S3**:
        
        ✔ Object storage basics
        
        ✔ Static hosting
        
        ✔ Versioning
        
        ✔ Lifecycle automation
        
        ✔ Event-driven architecture
        
        ✔ Encryption
        
        ✔ Pre-signed URLs
        
        This is **real-world S3 knowledge used in production systems**.
        
        ---
        
        # Next Service (Logical Progression)
        
        Now move to compute:
        
        👉 Amazon EC2
        
        Because:
        
        - S3 stores data
        - EC2 processes data
        - both are used together in almost every system
- EC2 Service
    - Launch, connect via SSH and run web server
        
        # 1️⃣ One-Line Overview
        
        We will **launch an EC2 instance, connect to it via SSH, and run a simple web server**.
        
        ---
        
        # 2️⃣ Steps (Console Practice — No Explanation)
        
        ## Launch Instance
        
        Step 1 — Open **EC2 Console**
        
        Step 2 — Click **Launch Instance**
        
        Step 3 — Name: `lab-ec2-instance`
        
        Step 4 — Select **Amazon Linux 2 AMI**
        
        Step 5 — Instance type: **t2.micro**
        
        Step 6 — Create new **Key Pair** → download `.pem` file
        
        Step 7 — Network settings → Allow **SSH (22)**
        
        Step 8 — Allow **HTTP (80)**
        
        Step 9 — Keep default storage
        
        Step 10 — Click **Launch Instance**
        
        ---
        
        ## Connect via SSH
        
        Step 11 — Select instance
        
        Step 12 — Click **Connect**
        
        Step 13 — Copy SSH command
        
        Example:
        
        ```bash
        ssh -i key.pem ec2-user@<public-ip>
        ```
        
        ---
        
        ## Run Web Server
        
        Step 14 — Run:
        
        ```bash
        sudo yum update -y
        ```
        
        Step 15 —
        
        ```bash
        sudo yum install httpd -y
        ```
        
        Step 16 —
        
        ```bash
        sudo systemctl start httpd
        ```
        
        Step 17 —
        
        ```bash
        sudo systemctl enable httpd
        ```
        
        Step 18 —
        
        ```bash
        echo "Hello from EC2" | sudo tee /var/www/html/index.html
        ```
        
        ---
        
        ## Test
        
        Step 19 — Copy **Public IP**
        
        Step 20 — Open in browser
        
        ---
        
        # 3️⃣ What Actually Happened Internally (Deep)
        
        When you launched EC2:
        
        1. AWS allocated a **virtual machine on physical hardware** using a hypervisor.
        
        ---
        
        2️⃣ AMI (Amazon Machine Image) was used:
        
        - contains OS
        - preconfigured software
        - boot configuration
        
        ---
        
        3️⃣ Instance creation process:
        
        ```
        Request → Allocate hardware → Attach storage → Configure network → Boot OS
        ```
        
        ---
        
        4️⃣ Networking:
        
        - Instance placed inside **default VPC**
        - Assigned **private IP**
        - Assigned **public IP** (if enabled)
        
        ---
        
        5️⃣ Security:
        
        - Security group acts as **virtual firewall**
        - Allows inbound/outbound traffic
        
        ---
        
        6️⃣ EBS Volume:
        
        - Root disk attached automatically
        - Persistent storage
        
        ---
        
        7️⃣ SSH Connection:
        
        - Uses key pair authentication
        - No password login
        - Secure remote access
        
        ---
        
        8️⃣ Web Server:
        
        When Apache started:
        
        ```
        Port 80 opened → HTTP server running → serving index.html
        ```
        
        ---
        
        # 4️⃣ CLI Reproduction
        
        ### Launch EC2
        
        ```bash
        aws ec2 run-instances \
        --image-id ami-xxxxxxxx \
        --instance-type t2.micro \
        --key-name your-key \
        --security-group-ids sg-xxxx \
        --subnet-id subnet-xxxx
        ```
        
        ---
        
        ### Describe Instance
        
        ```bash
        aws ec2 describe-instances
        ```
        
        ---
        
        ### Stop Instance
        
        ```bash
        aws ec2 stop-instances --instance-ids i-xxxx
        ```
        
        ---
        
        ### Terminate Instance
        
        ```bash
        aws ec2 terminate-instances --instance-ids i-xxxx
        ```
        
        ---
        
        # 5️⃣ Service Deep Dive
        
        EC2 provides **virtual servers in the cloud**.
        
        You can:
        
        - run applications
        - host websites
        - process data
        - run backend services
        
        ---
        
        ### Core Components
        
        - Instance → virtual machine
        - AMI → OS template
        - Instance Type → CPU, RAM configuration
        - EBS → storage
        - Security Group → firewall
        - Key Pair → SSH access
        
        ---
        
        ### Instance Lifecycle
        
        ```
        Pending → Running → Stopped → Terminated
        ```
        
        ---
        
        # 6️⃣ Use Cases
        
        EC2 is used for:
        
        - Web servers
        - Backend APIs
        - Microservices
        - Batch processing
        - Machine learning workloads
        - Game servers
        
        Example:
        
        ```
        Frontend → EC2 → Database
        ```
        
        ---
        
        # 7️⃣ Advanced Information / Assets
        
        ### Pricing Models
        
        - On-Demand → pay per usage
        - Reserved → long-term discount
        - Spot → cheaper but can terminate anytime
        
        ---
        
        ### Scaling
        
        1. Manual scaling
        2. Auto Scaling Groups (later topic)
        
        ---
        
        ### High Availability
        
        Deploy across: Multiple Availability Zones
        
        ---
        
        ### Elastic IP
        
        Static public IP address.
        
        ---
        
        ### Cost Risk
        
        Running instances continuously = cost
        
        Always:
        
        ```bash
        stop or terminate instances after practice
        ```
        
        ---
        
        # EC2 Status
        
        You now understand:
        
        ✔ Instance creation
        
        ✔ SSH access
        
        ✔ Web server hosting
        
        ✔ Basic compute model
        
        ---
        
        # Next EC2 Vertical (Critical)
        
        Next feature introduces **storage attached to EC2**:
        
        👉 **Amazon EBS**
        
        This will teach:
        
        - persistent storage
        - disk attachment
        - snapshots
        - real production storage behavior
        
        ---
        
    - **Amazon EBS**
        
        # 1️⃣ One-Line Overview
        
        We will **create and attach an EBS volume to an EC2 instance, then mount it as a usable disk**.
        
        ---
        
        # 2️⃣ Steps (Console Practice — No Explanation)
        
        ## Create EBS Volume
        
        Step 1 — Open **EC2 Console**
        
        Step 2 — Click **Volumes** (under Elastic Block Store)
        
        Step 3 — Click **Create Volume**
        
        Step 4 — Size: **8 GiB**
        
        Step 5 — Volume type: **gp3**
        
        Step 6 — Select same **Availability Zone** as EC2
        
        Step 7 — Click **Create Volume**
        
        ---
        
        ## Attach Volume
        
        Step 8 — Select created volume
        
        Step 9 — Click **Actions → Attach Volume**
        
        Step 10 — Select your EC2 instance
        
        Step 11 — Device name: `/dev/xvdf`
        
        Step 12 — Click **Attach**
        
        ---
        
        ## Connect to EC2
        
        Step 13 — SSH into EC2
        
        ---
        
        ## Format & Mount Disk
        
        Step 14 —
        
        ```bash
        lsblk
        ```
        
        Step 15 —
        
        ```bash
        sudo mkfs -t ext4 /dev/xvdf
        ```
        
        Step 16 —
        
        ```bash
        sudo mkdir /data
        ```
        
        Step 17 —
        
        ```bash
        sudo mount /dev/xvdf /data
        ```
        
        Step 18 —
        
        ```bash
        df -h
        ```
        
        ---
        
        # 3️⃣ What Actually Happened Internally (Deep)
        
        When you created the volume:
        
        1. AWS allocated **block storage** inside the selected AZ.
        
        ---
        
        2️⃣ EBS is:
        
        - network-attached storage
        - not physically inside EC2
        - connected over AWS internal network
        
        ---
        
        3️⃣ When attached:
        
        ```
        EC2 → EBS volume attached as device
        ```
        
        Linux sees it as:
        
        ```
        /dev/xvdf
        ```
        
        ---
        
        4️⃣ Formatting step:
        
        ```bash
        mkfs
        ```
        
        creates a **file system structure**:
        
        - inode table
        - blocks
        - metadata
        
        ---
        
        5️⃣ Mounting step:
        
        ```bash
        mount
        ```
        
        maps:
        
        ```
        /dev/xvdf → /data
        ```
        
        Now OS can:
        
        - read/write files
        - treat it like a disk
        
        ---
        
        6️⃣ Data flow:
        
        ```
        Application → OS → File System → EBS → AWS Storage
        ```
        
        ---
        
        7️⃣ Persistence behavior:
        
        Even if EC2 stops:
        
        ✔ Data remains
        
        ✔ Volume persists
        
        ---
        
        # 4️⃣ CLI Reproduction
        
        ### Create Volume
        
        ```bash
        aws ec2 create-volume \
        --size 8 \
        --volume-type gp3 \
        --availability-zone <az>
        ```
        
        ---
        
        ### Attach Volume
        
        ```bash
        aws ec2 attach-volume \
        --volume-id vol-xxxx \
        --instance-id i-xxxx \
        --device /dev/xvdf
        ```
        
        ---
        
        ### Describe Volumes
        
        ```bash
        aws ec2 describe-volumes
        ```
        
        ---
        
        # 5️⃣ Service Deep Dive
        
        EBS provides **block-level storage** for EC2.
        
        ---
        
        ### Key Properties
        
        - Persistent
        - Low latency
        - High performance
        - AZ-specific
        
        ---
        
        ### Volume Types
        
        - gp3 → general purpose (default)
        - io1/io2 → high IOPS
        - st1 → throughput optimized
        - sc1 → cold storage
        
        ---
        
        ### Root vs Additional Volume
        
        Root volume
        
        → OS disk
        
        Additional volume
        
        → data storage
        
        ---
        
        # 6️⃣ Use Cases
        
        EBS is used for:
        
        - Databases
        - Application storage
        - File systems
        - Logs
        - Persistent storage
        
        Example:
        
        ```
        EC2 → EBS → Database files
        ```
        
        ---
        
        # 7️⃣ Advanced Information / Assets
        
        ### Snapshots
        
        You can create backups:
        
        ```
        EBS → Snapshot → S3 (internally)
        ```
        
        Used for:
        
        - backup
        - restore
        - migration
        
        ---
        
        ### AZ Limitation
        
        EBS volume can only attach to:
        
        → EC2 in same AZ
        
        ---
        
        ### Detach & Reattach
        
        You can:
        
        - detach volume
        - attach to another EC2
        
        Used for:
        
        - recovery
        - debugging
        
        ---
        
        ### Performance
        
        EBS performance depends on:
        
        - volume type
        - IOPS
        - throughput
        
        ---
        
        ### Cost Model
        
        You pay for:
        
        - Storage (GB/month)
        - Provisioned IOPS (if applicable)
        - Snapshots
        
        ---
        
        # EC2 Progress
        
        You now understand:
        
        ✔ Compute (EC2 instance)
        
        ✔ Storage (EBS volume)
        
        You are building **real infrastructure layer knowledge**.
        
        ---
        
        # Next EC2 Vertical (Critical)
        
        Next feature introduces **scaling and reliability**:
        
        👉 **Auto Scaling + Load Balancer**
        
        Which involves:
        
        - Elastic Load Balancing
        - auto-scaling EC2 instances
        
        This is core of **high availability systems**.
        
        ---
        
    - **Auto Scaling + Load Balancer**
        
        # 1️⃣ One-Line Overview
        
        We will **create a load balancer and auto scaling group to distribute traffic across multiple EC2 instances automatically**.
        
        ---
        
        # 2️⃣ Steps (Console Practice — No Explanation)
        
        ## Create Launch Template
        
        Step 1 — Open **EC2 Console**
        
        Step 2 — Click **Launch Templates**
        
        Step 3 — Click **Create launch template**
        
        Step 4 — Name: `lab-template`
        
        Step 5 — Select **Amazon Linux 2 AMI**
        
        Step 6 — Instance type: **t2.micro**
        
        Step 7 — Select key pair
        
        Step 8 — Add security group (allow HTTP)
        
        ---
        
        ### Add User Data (Important)
        
        Step 9 — Paste:
        
        ```bash
        #!/bin/bash
        yum install httpd -y
        systemctl start httpd
        systemctl enable httpd
        echo "Hello from Auto Scaling Instance" > /var/www/html/index.html
        ```
        
        Step 10 — Click **Create template**
        
        ---
        
        ## Create Load Balancer
        
        Step 11 — Go to **Load Balancers**
        
        Step 12 — Click **Create Load Balancer**
        
        Step 13 — Choose **Application Load Balancer**
        
        Step 14 — Name: `lab-alb`
        
        Step 15 — Scheme: Internet-facing
        
        Step 16 — Select VPC (default)
        
        Step 17 — Select **2 subnets (different AZs)**
        
        Step 18 — Security group: allow HTTP
        
        ---
        
        ### Create Target Group
        
        Step 19 — Click **Create target group**
        
        Step 20 — Type: Instances
        
        Step 21 — Name: `lab-target-group`
        
        Step 22 — Protocol: HTTP
        
        Step 23 — Click **Create**
        
        ---
        
        ### Attach Target Group
        
        Step 24 — Select target group in ALB setup
        
        Step 25 — Click **Create Load Balancer**
        
        ---
        
        ## Create Auto Scaling Group
        
        Step 26 — Go to **Auto Scaling Groups**
        
        Step 27 — Click **Create Auto Scaling Group**
        
        Step 28 — Name: `lab-asg`
        
        Step 29 — Select launch template `lab-template`
        
        Step 30 — Select VPC + subnets
        
        Step 31 — Attach to existing load balancer
        
        Step 32 — Select `lab-target-group`
        
        ---
        
        ### Configure Scaling
        
        Step 33 — Desired capacity: **2**
        
        Step 34 — Min: **1**
        
        Step 35 — Max: **3**
        
        Step 36 — Click **Create Auto Scaling Group**
        
        ---
        
        ## Test
        
        Step 37 — Copy **Load Balancer DNS**
        
        Step 38 — Open in browser
        
        Step 39 — Refresh multiple times
        
        ---
        
        # 3️⃣ What Actually Happened Internally (Deep)
        
        When you created the system:
        
        ---
        
        ### 1️⃣ Launch Template
        
        Defines:
        
        - AMI
        - instance type
        - startup script
        
        This acts as a **blueprint for EC2 instances**.
        
        ---
        
        ### 2️⃣ Auto Scaling Group (ASG)
        
        ASG maintains:
        
        ```
        Desired number of instances
        ```
        
        If instance fails:
        
        ```
        ASG → detects failure → launches new instance
        ```
        
        ---
        
        ### 3️⃣ Load Balancer Flow
        
        ```
        User → Load Balancer → EC2 instances
        ```
        
        ---
        
        ### 4️⃣ Request Routing
        
        Load balancer:
        
        - receives HTTP request
        - selects healthy instance
        - forwards request
        
        ---
        
        ### 5️⃣ Health Checks
        
        Load balancer continuously checks:
        
        ```
        GET /
        ```
        
        If instance fails:
        
        - removed from rotation
        
        ---
        
        ### 6️⃣ Scaling Behavior
        
        When load increases:
        
        ```
        ASG → launches more EC2
        ```
        
        When load decreases:
        
        ```
        ASG → terminates extra EC2
        ```
        
        ---
        
        ### 7️⃣ Multi-AZ Architecture
        
        Instances run in:
        
        - multiple Availability Zones
        
        Provides:
        
        ✔ fault tolerance
        
        ✔ high availability
        
        ---
        
        # 4️⃣ CLI Reproduction (Simplified)
        
        ### Create Launch Template
        
        ```bash
        aws ec2 create-launch-template \
        --launch-template-name lab-template \
        --version-description v1
        ```
        
        ---
        
        ### Create Auto Scaling Group
        
        ```bash
        aws autoscaling create-auto-scaling-group \
        --auto-scaling-group-name lab-asg \
        --launch-template LaunchTemplateName=lab-template \
        --min-size 1 \
        --max-size 3 \
        --desired-capacity 2
        ```
        
        ---
        
        *(Load balancer CLI is complex — usually done via console in practice)*
        
        ---
        
        # 5️⃣ Service Deep Dive
        
        ### Elastic Load Balancer Types
        
        - Application Load Balancer (ALB) → HTTP/HTTPS (Layer 7)
        - Network Load Balancer (NLB) → TCP/UDP (Layer 4)
        - Gateway Load Balancer → advanced networking
        
        ---
        
        ### Auto Scaling Components
        
        - Launch Template
        - Auto Scaling Group
        - Scaling Policies
        - Health Checks
        
        ---
        
        # 6️⃣ Use Cases
        
        Used for:
        
        - High traffic web apps
        - Microservices
        - Fault-tolerant systems
        - Backend APIs
        
        Example:
        
        ```
        Users → ALB → EC2 cluster → Database
        ```
        
        ---
        
        # 7️⃣ Advanced Information / Assets
        
        ### Scaling Policies
        
        You can scale based on:
        
        - CPU usage
        - Network traffic
        - Custom metrics
        
        ---
        
        ### Sticky Sessions
        
        Load balancer can route user to same instance.
        
        ---
        
        ### Rolling Updates
        
        Update instances without downtime.
        
        ---
        
        ### Cost Impact
        
        More instances = more cost
        
        Auto scaling helps:
        
        ✔ reduce cost
        
        ✔ match demand
        
        ---
        
        ### Production Pattern
        
        ```
        ALB → Auto Scaling → Multi-AZ EC2
        ```
        
        This is **standard architecture in real systems**.
        
        ---
        
        # EC2 Status
        
        You now understand:
        
        ✔ EC2 basics
        
        ✔ EBS storage
        
        ✔ Load balancing
        
        ✔ Auto scaling
        
        This is **core compute infrastructure knowledge**.
        
        ---
        
        # Next EC2 Vertical (Final)
        
        Next we cover:
        
        👉 **AMI (Amazon Machine Image)**
        
        This teaches:
        
        - creating reusable server images
        - cloning infrastructure
        - faster deployments
    - **AMI (Amazon Machine Image)**
        
        ---
        
        # 1️⃣ One-Line Overview
        
        We will **create a custom AMI from an EC2 instance and launch a new instance using that image**.
        
        ---
        
        # 2️⃣ Steps (Console Practice — No Explanation)
        
        ## Prepare Instance
        
        Step 1 — Open **EC2 Console**
        
        Step 2 — Select your running instance
        
        Step 3 — Ensure your web server is running (already done)
        
        ---
        
        ## Create AMI
        
        Step 4 — Click **Actions → Image and templates → Create Image**
        
        Step 5 — Name: `lab-custom-ami`
        
        Step 6 — Keep default settings
        
        Step 7 — Click **Create Image**
        
        ---
        
        ## Wait for AMI
        
        Step 8 — Go to **AMIs section**
        
        Step 9 — Wait until status = **Available**
        
        ---
        
        ## Launch Instance from AMI
        
        Step 10 — Select created AMI
        
        Step 11 — Click **Launch Instance from AMI**
        
        Step 12 — Instance type: **t2.micro**
        
        Step 13 — Select key pair
        
        Step 14 — Allow HTTP (80)
        
        Step 15 — Click **Launch Instance**
        
        ---
        
        ## Test
        
        Step 16 — Copy public IP of new instance
        
        Step 17 — Open in browser
        
        ---
        
        # 3️⃣ What Actually Happened Internally (Deep)
        
        When you created the AMI:
        
        ---
        
        ### 1️⃣ Snapshot Creation
        
        AWS created a **snapshot of the root EBS volume**.
        
        ```
        EBS Volume → Snapshot → AMI
        ```
        
        Snapshots are stored internally in S3.
        
        ---
        
        ### 2️⃣ Image Metadata
        
        AMI contains:
        
        - OS configuration
        - installed software
        - file system state
        - boot instructions
        
        ---
        
        ### 3️⃣ Instance Template
        
        AMI acts as a **blueprint for launching new instances**.
        
        ---
        
        ### 4️⃣ Launching New Instance
        
        When you launched from AMI:
        
        ```
        AMI → New EBS Volume → EC2 Instance Boot
        ```
        
        ---
        
        ### 5️⃣ Result
        
        New instance is:
        
        ✔ identical to original
        
        ✔ same software
        
        ✔ same configuration
        
        ---
        
        ### 6️⃣ Key Concept
        
        AMI = **frozen state of a server**
        
        ---
        
        # 4️⃣ CLI Reproduction
        
        ### Create AMI
        
        ```bash
        aws ec2 create-image \
        --instance-id i-xxxx \
        --name "lab-custom-ami-cli"
        ```
        
        ---
        
        ### Describe AMIs
        
        ```bash
        aws ec2 describe-images --owners self
        ```
        
        ---
        
        ### Launch Instance from AMI
        
        ```bash
        aws ec2 run-instances \
        --image-id ami-xxxx \
        --instance-type t2.micro
        ```
        
        ---
        
        # 5️⃣ Service Deep Dive
        
        AMI is a **pre-configured template used to launch EC2 instances**.
        
        ---
        
        ### Components of AMI
        
        - Root volume snapshot
        - Launch permissions
        - Block device mapping
        
        ---
        
        ### Types of AMIs
        
        - AWS-provided → ready-to-use images
        - Custom AMIs → created by you
        - Marketplace AMIs → third-party software
        
        ---
        
        # 6️⃣ Use Cases
        
        AMI is used for:
        
        - Quick server deployment
        - Cloning environments
        - Auto Scaling templates
        - Backup of system state
        - Pre-configured applications
        
        Example:
        
        ```
        Configured server → AMI → launch 100 identical servers
        ```
        
        ---
        
        # 7️⃣ Advanced Information / Assets
        
        ### Golden Image Pattern
        
        Create one perfect server:
        
        ```
        Configure → Harden → Install → Create AMI
        ```
        
        Use it everywhere.
        
        ---
        
        ### Auto Scaling Integration
        
        ASG uses AMIs to:
        
        ```
        Launch identical instances automatically
        ```
        
        ---
        
        ### Update Strategy
        
        To update system:
        
        ```
        New AMI → replace old instances
        ```
        
        ---
        
        ### Storage Impact
        
        AMI uses: → EBS snapshots
        
        Storage cost applies.
        
        ---
        
        ### Regional Limitation
        
        AMI exists in:
        
        → specific region
        
        Can copy to other regions.
        
        ---
        
        # EC2 Mastery Completed ✅
        
        You now have:
        
        ✔ Instance lifecycle
        
        ✔ SSH access
        
        ✔ Web hosting
        
        ✔ EBS storage
        
        ✔ Load balancing
        
        ✔ Auto scaling
        
        ✔ AMI creation
        
        This is **strong real-world EC2 knowledge**.
        
        ---
        
        # Next Logical Service
        
        Now move to networking foundation:
        
        👉 Amazon VPC
        
        Because:
        
        - EC2 runs inside VPC
        - networking controls everything
        - required for advanced architectures
- **Amazon VPC**
    - **Amazon VPC**
        
        # 1️⃣ One-Line Overview
        
        We will **create a custom VPC with public subnet, internet gateway, and launch an EC2 instance inside it**.
        
        ---
        
        # 2️⃣ Steps (Console Practice — No Explanation)
        
        ## Create VPC
        
        Step 1 — Open **VPC Console**
        
        Step 2 — Click **Create VPC**
        
        Step 3 — Choose **VPC only**
        
        Step 4 — Name: `lab-vpc`
        
        Step 5 — IPv4 CIDR: `10.0.0.0/16`
        
        Step 6 — Click **Create VPC**
        
        ---
        
        ## Create Subnet
        
        Step 7 — Go to **Subnets**
        
        Step 8 — Click **Create subnet**
        
        Step 9 — Select VPC `lab-vpc`
        
        Step 10 — Name: `lab-public-subnet`
        
        Step 11 — CIDR: `10.0.1.0/24`
        
        Step 12 — Select AZ
        
        Step 13 — Click **Create subnet**
        
        ---
        
        ## Create Internet Gateway
        
        Step 14 — Go to **Internet Gateways**
        
        Step 15 — Click **Create Internet Gateway**
        
        Step 16 — Name: `lab-igw`
        
        Step 17 — Click **Create**
        
        ---
        
        ## Attach Internet Gateway
        
        Step 18 — Select IGW
        
        Step 19 — Click **Actions → Attach to VPC**
        
        Step 20 — Select `lab-vpc`
        
        ---
        
        ## Create Route Table
        
        Step 21 — Go to **Route Tables**
        
        Step 22 — Click **Create route table**
        
        Step 23 — Name: `lab-rt`
        
        Step 24 — Select VPC
        
        Step 25 — Click **Create**
        
        ---
        
        ## Add Route
        
        Step 26 — Select route table
        
        Step 27 — Click **Edit routes**
        
        Step 28 — Add route:
        
        ```
        Destination: 0.0.0.0/0
        Target: Internet Gateway
        ```
        
        Step 29 — Save
        
        ---
        
        ## Associate Subnet
        
        Step 30 — Go to **Subnet associations**
        
        Step 31 — Associate with `lab-public-subnet`
        
        ---
        
        ## Launch EC2 in VPC
        
        Step 32 — Open **EC2 Console**
        
        Step 33 — Launch instance
        
        Step 34 — Select VPC `lab-vpc`
        
        Step 35 — Select subnet `lab-public-subnet`
        
        Step 36 — Enable **Auto-assign public IP**
        
        Step 37 — Allow SSH + HTTP
        
        Step 38 — Launch instance
        
        ---
        
        ## Test
        
        Step 39 — SSH into instance
        
        Step 40 — Open public IP in browser
        
        ---
        
        # 3️⃣ What Actually Happened Internally (Deep)
        
        ---
        
        ### 1️⃣ VPC Creation
        
        VPC is a **virtual network isolated inside AWS**.
        
        ```
        10.0.0.0/16 → private IP range
        ```
        
        This defines all IP addresses available.
        
        ---
        
        ### 2️⃣ Subnet
        
        Subnet divides VPC:
        
        ```
        10.0.0.0/16 → 10.0.1.0/24
        ```
        
        Subnet exists in:
        
        → one Availability Zone
        
        ---
        
        ### 3️⃣ Internet Gateway (IGW)
        
        IGW enables:
        
        ```
        VPC ↔ Internet communication
        ```
        
        Without IGW:
        
        ❌ no internet access
        
        ---
        
        ### 4️⃣ Route Table
        
        Defines traffic routing:
        
        ```
        0.0.0.0/0 → IGW
        ```
        
        Meaning:
        
        All external traffic goes to internet.
        
        ---
        
        ### 5️⃣ Public Subnet
        
        A subnet becomes **public** if:
        
        ✔ route to IGW
        
        ✔ instance has public IP
        
        ---
        
        ### 6️⃣ EC2 Networking Flow
        
        ```
        User → Internet → IGW → VPC → Subnet → EC2
        ```
        
        ---
        
        ### 7️⃣ Private IP vs Public IP
        
        Private IP
        
        → internal communication
        
        Public IP
        
        → internet access
        
        ---
        
        # 4️⃣ CLI Reproduction
        
        ### Create VPC
        
        ```bash
        aws ec2 create-vpc --cidr-block 10.0.0.0/16
        ```
        
        ---
        
        ### Create Subnet
        
        ```bash
        aws ec2 create-subnet \
        --vpc-id vpc-xxxx \
        --cidr-block 10.0.1.0/24
        ```
        
        ---
        
        ### Create IGW
        
        ```bash
        aws ec2 create-internet-gateway
        ```
        
        ---
        
        ### Attach IGW
        
        ```bash
        aws ec2 attach-internet-gateway \
        --internet-gateway-id igw-xxxx \
        --vpc-id vpc-xxxx
        ```
        
        ---
        
        ### Create Route
        
        ```bash
        aws ec2 create-route \
        --route-table-id rtb-xxxx \
        --destination-cidr-block 0.0.0.0/0 \
        --gateway-id igw-xxxx
        ```
        
        ---
        
        # 5️⃣ Service Deep Dive
        
        VPC provides **network isolation and control**.
        
        ---
        
        ### Core Components
        
        VPC
        
        → network
        
        Subnet
        
        → segment
        
        Route Table
        
        → traffic rules
        
        Internet Gateway
        
        → internet access
        
        ---
        
        ### Types of Subnets
        
        Public subnet
        
        → internet access
        
        Private subnet
        
        → no direct internet
        
        ---
        
        # 6️⃣ Use Cases
        
        VPC is used for:
        
        Application isolation
        
        Secure networking
        
        Multi-tier architectures
        
        Private backend systems
        
        Example:
        
        ```
        Public subnet → Web server
        Private subnet → Database
        ```
        
        ---
        
        # 7️⃣ Advanced Information / Assets
        
        ### CIDR Planning
        
        Choose IP ranges carefully:
        
        ```
        10.0.0.0/16 → 65,536 IPs
        ```
        
        ---
        
        ### Default VPC vs Custom VPC
        
        Default VPC
        
        → auto-configured
        
        Custom VPC
        
        → full control
        
        ---
        
        ### Security Layers
        
        Security Groups
        
        → instance level
        
        Network ACLs
        
        → subnet level
        
        ---
        
        ### High Availability
        
        Use multiple subnets across AZs.
        
        ---
        
        ### Cost
        
        VPC itself is free
        
        Charges apply to:
        
        - NAT Gateway
        - data transfer
        
        ---
        
        # VPC Progress
        
        You now understand:
        
        ✔ VPC creation
        
        ✔ Subnets
        
        ✔ Internet connectivity
        
        ✔ Routing
        
        ---
        
        # Next VPC Vertical (Critical)
        
        Next concept unlocks **secure architecture design**:
        
        👉 **Private Subnet + NAT Gateway**
        
        This teaches:
        
        - private instances
        - outbound internet access
        - secure backend design
        
        ---
        
        Say:
        
        **Continue VPC**
        
        and we go deeper.
        
    - Private Subnet + NAT Gateway
        
        # 1️⃣ One-Line Overview
        
        We will **create a private subnet and use a NAT Gateway to allow outbound internet access without exposing instances publicly**.
        
        ---
        
        # 2️⃣ Steps (Console Practice — No Explanation)
        
        ## Create Private Subnet
        
        Step 1 — Open **VPC Console**
        
        Step 2 — Go to **Subnets**
        
        Step 3 — Click **Create subnet**
        
        Step 4 — Select VPC `lab-vpc`
        
        Step 5 — Name: `lab-private-subnet`
        
        Step 6 — CIDR: `10.0.2.0/24`
        
        Step 7 — Select a different AZ (optional)
        
        Step 8 — Click **Create subnet**
        
        ---
        
        ## Create NAT Gateway
        
        Step 9 — Go to **NAT Gateways**
        
        Step 10 — Click **Create NAT Gateway**
        
        Step 11 — Select **public subnet** (`lab-public-subnet`)
        
        Step 12 — Allocate **Elastic IP**
        
        Step 13 — Click **Create NAT Gateway**
        
        ---
        
        ## Create Route Table for Private Subnet
        
        Step 14 — Go to **Route Tables**
        
        Step 15 — Click **Create route table**
        
        Step 16 — Name: `lab-private-rt`
        
        Step 17 — Select VPC
        
        Step 18 — Click **Create**
        
        ---
        
        ## Add NAT Route
        
        Step 19 — Select `lab-private-rt`
        
        Step 20 — Click **Edit routes**
        
        Step 21 — Add route:
        
        ```
        Destination: 0.0.0.0/0
        Target: NAT Gateway
        ```
        
        Step 22 — Save
        
        ---
        
        ## Associate Private Subnet
        
        Step 23 — Go to **Subnet associations**
        
        Step 24 — Associate with `lab-private-subnet`
        
        ---
        
        ## Launch EC2 in Private Subnet
        
        Step 25 — Open **EC2 Console**
        
        Step 26 — Launch instance
        
        Step 27 — Select VPC `lab-vpc`
        
        Step 28 — Select `lab-private-subnet`
        
        Step 29 — Disable public IP
        
        Step 30 — Allow SSH (for later via bastion if needed)
        
        Step 31 — Launch instance
        
        ---
        
        # 3️⃣ What Actually Happened Internally (Deep)
        
        ---
        
        ### 1️⃣ Private Subnet Behavior
        
        Private subnet has:
        
        ❌ No route to Internet Gateway
        
        ❌ No public IP
        
        Meaning:
        
        → cannot be accessed from internet
        
        ---
        
        ### 2️⃣ NAT Gateway Role
        
        NAT Gateway enables:
        
        ```
        Private EC2 → Internet (outbound only)
        ```
        
        ---
        
        ### 3️⃣ Traffic Flow
        
        ```
        Private EC2 → Route Table → NAT Gateway → Internet
        ```
        
        ---
        
        ### 4️⃣ Return Traffic
        
        ```
        Internet → NAT Gateway → Private EC2
        ```
        
        But:
        
        ❌ internet cannot initiate connection
        
        ---
        
        ### 5️⃣ Security Model
        
        Private instance:
        
        ✔ can download updates
        
        ✔ can access APIs
        
        ❌ cannot be accessed externally
        
        ---
        
        ### 6️⃣ NAT Gateway Placement
        
        NAT must be in:
        
        ✔ public subnet
        
        ✔ attached to IGW
        
        ---
        
        ### 7️⃣ Real Behavior
        
        ```
        App server → NAT → internet (updates, APIs)
        ```
        
        ---
        
        # 4️⃣ CLI Reproduction
        
        ### Create Private Subnet
        
        ```bash
        aws ec2 create-subnet \
        --vpc-id vpc-xxxx \
        --cidr-block 10.0.2.0/24
        ```
        
        ---
        
        ### Allocate Elastic IP
        
        ```bash
        aws ec2 allocate-address
        ```
        
        ---
        
        ### Create NAT Gateway
        
        ```bash
        aws ec2 create-nat-gateway \
        --subnet-id subnet-public \
        --allocation-id eip-xxxx
        ```
        
        ---
        
        ### Create Route
        
        ```bash
        aws ec2 create-route \
        --route-table-id rtb-private \
        --destination-cidr-block 0.0.0.0/0 \
        --nat-gateway-id nat-xxxx
        ```
        
        ---
        
        # 5️⃣ Service Deep Dive
        
        ### Public vs Private Architecture
        
        Public Subnet
        
        → internet-facing
        
        Private Subnet
        
        → internal services
        
        ---
        
        ### NAT Gateway vs Internet Gateway
        
        IGW
        
        → bidirectional internet access
        
        NAT
        
        → outbound only
        
        ---
        
        ### Isolation Model
        
        ```
        Public Layer → exposed
        Private Layer → protected
        ```
        
        ---
        
        # 6️⃣ Use Cases
        
        Private subnets are used for:
        
        Databases
        
        Backend services
        
        Internal APIs
        
        Secure processing systems
        
        Example:
        
        ```
        ALB → Public EC2 → Private EC2 → Database
        ```
        
        ---
        
        # 7️⃣ Advanced Information / Assets
        
        ### Bastion Host (Important)
        
        To access private EC2:
        
        ```
        SSH → Bastion (public) → Private EC2
        ```
        
        ---
        
        ### NAT Gateway Cost
        
        ⚠️ Expensive service
        
        Charged for:
        
        - hourly usage
        - data processing
        
        ---
        
        ### High Availability
        
        Best practice:
        
        - NAT per AZ
        
        ---
        
        ### Alternative (Cheaper)
        
        Use:
        
        NAT Instance (manual setup)
        
        ---
        
        ### Real Architecture Pattern
        
        ```
        Internet
         ↓
        ALB (public)
         ↓
        EC2 (public)
         ↓
        EC2 (private)
         ↓
        Database
        ```
        
        ---
        
        # VPC Progress
        
        You now understand:
        
        ✔ Public subnet
        
        ✔ Private subnet
        
        ✔ Internet Gateway
        
        ✔ NAT Gateway
        
        ✔ Routing
        
        This is **core networking architecture knowledge**.
        
        ---
        
        # Next VPC Vertical (Critical)
        
        Next concept:
        
        👉 **Security Groups vs Network ACLs**
        
        This teaches:
        
        - firewall rules
        - traffic control
        - layered security
        
        ---
        
        Say:
        
        **Continue VPC**
        
        and we go deeper.
        
    - Security Groups vs Network ACLs
        
        Service: **Amazon VPC**
        
        Vertical Practice #3 (Security Layer)
        
        Focus: **Security Groups vs Network ACLs**
        
        ---
        
        # 1️⃣ One-Line Overview
        
        We will **configure Security Groups and Network ACLs to control inbound and outbound traffic to EC2 instances**.
        
        ---
        
        # 2️⃣ Steps (Console Practice — No Explanation)
        
        ## Security Group
        
        Step 1 — Open **EC2 Console**
        
        Step 2 — Go to **Security Groups**
        
        Step 3 — Click **Create security group**
        
        Step 4 — Name: `lab-sg`
        
        Step 5 — Select VPC `lab-vpc`
        
        ---
        
        ### Add Rules
        
        Step 6 — Add inbound rule:
        
        - Type: SSH (22)
        - Source: My IP
        
        Step 7 — Add inbound rule:
        
        - Type: HTTP (80)
        - Source: Anywhere
        
        Step 8 — Leave outbound as default (Allow all)
        
        Step 9 — Click **Create security group**
        
        ---
        
        ## Attach Security Group
        
        Step 10 — Go to **EC2 Instances**
        
        Step 11 — Select instance
        
        Step 12 — Actions → Security → Change security groups
        
        Step 13 — Select `lab-sg`
        
        Step 14 — Save
        
        ---
        
        ## Network ACL
        
        Step 15 — Open **VPC Console**
        
        Step 16 — Go to **Network ACLs**
        
        Step 17 — Click **Create Network ACL**
        
        Step 18 — Name: `lab-nacl`
        
        Step 19 — Select VPC
        
        Step 20 — Click **Create**
        
        ---
        
        ### Configure NACL Rules
        
        Step 21 — Select NACL
        
        Step 22 — Edit **Inbound rules**
        
        Add:
        
        ```
        Rule 100 → Allow HTTP (80) → 0.0.0.0/0
        Rule 110 → Allow SSH (22) → Your IP
        Rule * → Deny
        ```
        
        ---
        
        Step 23 — Edit **Outbound rules**
        
        Add:
        
        ```
        Rule 100 → Allow all traffic → 0.0.0.0/0
        ```
        
        ---
        
        ## Associate NACL
        
        Step 24 — Go to **Subnet associations**
        
        Step 25 — Associate with your subnet
        
        ---
        
        # 3️⃣ What Actually Happened Internally (Deep)
        
        ---
        
        ## 1️⃣ Security Group Behavior
        
        Security Groups are:
        
        ✔ **stateful firewalls**
        
        Meaning:
        
        If inbound allowed → outbound response automatically allowed.
        
        ---
        
        ### Flow Example
        
        ```
        User → EC2 (port 80 allowed) → Response allowed automatically
        ```
        
        ---
        
        ## 2️⃣ Network ACL Behavior
        
        NACLs are:
        
        ✔ **stateless firewalls**
        
        Meaning:
        
        Inbound and outbound rules must be defined separately.
        
        ---
        
        ### Flow Example
        
        ```
        Inbound allow → outbound must also allow
        ```
        
        Otherwise:
        
        ❌ traffic blocked
        
        ---
        
        ## 3️⃣ Layered Security Model
        
        ```
        Internet → NACL → Security Group → EC2
        ```
        
        ---
        
        ## 4️⃣ Rule Processing
        
        NACL:
        
        - rules evaluated in order
        - first match wins
        
        Security Group:
        
        - evaluates all rules
        - allow-based only
        
        ---
        
        ## 5️⃣ Default Behavior
        
        Security Group:
        
        ❌ deny all inbound
        
        ✔ allow all outbound
        
        NACL:
        
        ✔ allow all (default)
        
        ---
        
        # 4️⃣ CLI Reproduction
        
        ### Create Security Group
        
        ```bash
        aws ec2 create-security-group \
        --group-name lab-sg \
        --description "lab sg" \
        --vpc-id vpc-xxxx
        ```
        
        ---
        
        ### Add Rule
        
        ```bash
        aws ec2 authorize-security-group-ingress \
        --group-id sg-xxxx \
        --protocol tcp \
        --port 80 \
        --cidr 0.0.0.0/0
        ```
        
        ---
        
        ### Create NACL
        
        ```bash
        aws ec2 create-network-acl --vpc-id vpc-xxxx
        ```
        
        ---
        
        ### Add Rule
        
        ```bash
        aws ec2 create-network-acl-entry \
        --network-acl-id acl-xxxx \
        --rule-number 100 \
        --protocol tcp \
        --port-range From=80,To=80 \
        --cidr-block 0.0.0.0/0 \
        --rule-action allow \
        --egress
        ```
        
        ---
        
        # 5️⃣ Service Deep Dive
        
        ### Security Groups
        
        - Instance-level firewall
        - Stateful
        - Allow rules only
        
        ---
        
        ### Network ACLs
        
        - Subnet-level firewall
        - Stateless
        - Allow + Deny rules
        
        ---
        
        # 6️⃣ Use Cases
        
        Security Groups:
        
        Control access to EC2
        
        Restrict ports
        
        Secure applications
        
        ---
        
        NACLs:
        
        Subnet-level restrictions
        
        Block specific IP ranges
        
        Extra security layer
        
        ---
        
        Example:
        
        ```
        SG → allow app traffic
        NACL → block malicious IP
        ```
        
        ---
        
        # 7️⃣ Advanced Information / Assets
        
        ### Key Differences
        
        | Feature | Security Group | NACL |
        | --- | --- | --- |
        | Level | Instance | Subnet |
        | Type | Stateful | Stateless |
        | Rules | Allow only | Allow + Deny |
        | Evaluation | All rules | Ordered |
        
        ---
        
        ### Best Practice
        
        Use:
        
        ✔ Security Groups for most control
        
        ✔ NACL only when needed
        
        ---
        
        ### Debugging Tip
        
        If traffic fails:
        
        Check:
        
        1. Security Group
        2. NACL
        3. Route Table
        
        ---
        
        ### Real Architecture
        
        ```
        Internet → NACL → ALB → EC2 → Security Group
        ```
        
        ---
        
        # VPC Mastery Completed ✅
        
        You now understand:
        
        ✔ VPC
        
        ✔ Public & Private subnets
        
        ✔ Internet & NAT
        
        ✔ Routing
        
        ✔ Security layers
        
        This is **strong real-world networking knowledge**.
        
        ---
        
        # Next Logical Service
        
        Now move to database layer:
        
        👉 Amazon RDS
        
        Because:
        
        - EC2 = compute
        - S3 = storage
        - VPC = networking
        - RDS = data layer
        
        ---
        
        Tell me:
        
        **Start RDS**
        
        and we continue.