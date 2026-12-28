Assistant: Here is the 1-hour class split into 4 parts, one per file. The timings are for teaching your students:

| Part | Topic | Class time |
|---|---|---|
| 1 | Cloud concepts and shared responsibility | 15 min |
| 2 | Regions and Availability Zones | 10 min |
| 3 | EC2 and launching an instance | 20 min |
| 4 | Linux architecture, distributions, file system | 15 min |

Save this one as `01-cloud-computing.md`:

# ☁️ Part 1: Cloud Computing Concepts

> 🎯 **Goal:** Explain cloud, IaaS, PaaS, SaaS, and shared responsibility in your own words.

---

## 1. What is Cloud Computing?

**Renting computing resources over the internet and paying for what you use.**

💡 **Think of electricity:** you don't build a power plant at home. You plug in and pay the bill.

| Before cloud | With cloud |
|---|---|
| Buy servers | Rent servers |
| Wait days or weeks | Ready in minutes |
| Large upfront cost | Pay as you go |
| Hard to scale | Scale up or down easily |

**Popular providers:** AWS, Microsoft Azure, Google Cloud

---

## 2. IaaS, PaaS, SaaS 🍕

| Model | Pizza example | You manage | Real example |
|---|---|---|---|
| **IaaS** | Rent a kitchen, cook it yourself | OS, app, data | Amazon EC2 |
| **PaaS** | Kitchen staff cook your recipe | App code, data | AWS Elastic Beanstalk |
| **SaaS** | Eat at a restaurant | Your data, users, settings | Gmail |

### 🧠 Memory trick

- **I**aaS = **I** build on it
- **P**aaS = **P**ut your code on it
- **S**aaS = **S**ign in and use it

---

## 3. Shared Responsibility Model 🔐

**Security is shared between AWS and you.**

🏢 **Think of an apartment:** the owner secures the building. You lock your own door.

| AWS: security **OF** the cloud | You: security **IN** the cloud |
|---|---|
| Data centers | Your data |
| Physical hardware | Users and permissions |
| Physical network | Firewall rules (security groups) |
| Virtualization layer | OS updates on EC2 |

> ⚠️ Your share changes by service. You manage more with EC2 and less with managed services.

---

## 4. Interview Questions 💼

<details>
<summary>What is cloud computing?</summary>

On-demand computing resources delivered over the internet with pay-as-you-go pricing.
</details>

<details>
<summary>Is EC2 IaaS, PaaS, or SaaS?</summary>

IaaS. AWS provides the virtual server, and you manage the OS and applications.
</details>

<details>
<summary>Who patches the operating system on EC2?</summary>

The customer. AWS patches the underlying host infrastructure.
</details>

---

## 5. Quick Practice ✍️

Label each one IaaS, PaaS, or SaaS:

1. Google Docs
2. Amazon EC2
3. Heroku

<details>
<summary>Show answers</summary>

1. SaaS
2. IaaS
3. PaaS
</details>

---

## 📌 Remember This

- Cloud = **rent, don't buy**
- IaaS = **build**, PaaS = **deploy**, SaaS = **use**
- AWS secures the cloud, **you secure what you put in it**

➡️ **Next:** Part 2: AWS Regions and Availability Zones


**Teaching tip:** Before showing the table in section 2, ask students which apps they used today. Most will be SaaS, which gives them an example they already know.

Say **"next"** and I'll write Part 2.

You: next

Assistant: Save this one as `02-aws-global-infrastructure.md`:

# 🌍 Part 2: AWS Regions and Availability Zones

> 🎯 **Goal:** Explain Regions and AZs, and choose the right Region for an application.

---

## 1. The Big Picture

🏙️ **Think of a pizza chain:**

| Pizza chain | AWS | Meaning |
|---|---|---|
| City | **Region** | A geographic area |
| Separate branches in the city | **Availability Zone (AZ)** | One or more data centers |
| Small pickup counters | **Edge location** | Delivers content close to users |

```text
Region: Mumbai (ap-south-1)
├── AZ: ap-south-1a
├── AZ: ap-south-1b
└── AZ: ap-south-1c
```

---

## 2. What is a Region?

A **Region** is a geographic area containing multiple, isolated AZs.

| Region name | Region code |
|---|---|
| N. Virginia | `us-east-1` |
| Ireland | `eu-west-1` |
| Mumbai | `ap-south-1` |

### How to choose a Region: remember **CLPS**

- **C**ompliance: must the data stay in a certain country?
- **L**atency: which Region is close to your users?
- **P**rice: costs differ by Region
- **S**ervices: is the service you need available there?

---

## 3. What is an Availability Zone?

An **AZ** is one or more data centers with independent power, cooling, and networking.

- AZs in a Region are **physically separate**
- They are connected by **fast, low-latency networks**
- AZ name = Region code + letter, such as `ap-south-1a`

### Why use more than one AZ?

```text
            Users
              |
        Load Balancer
         /         \
   Server 1      Server 2
    AZ-a ❌       AZ-b ✅
```

If AZ-a fails, Server 2 can keep serving users. This is called **high availability**.

> ⚠️ This is not automatic. **You** must design your application to use multiple AZs.

---

## 4. What is an Edge Location?

A site that **caches content near users** so it loads faster. Amazon CloudFront, the AWS content delivery network, uses edge locations.

🎬 **Example:** a user in Chennai can get a cached video from a nearby location instead of a distant server.

---

## 5. Interview Questions 💼

<details>
<summary>What is the difference between a Region and an AZ?</summary>

A Region is a geographic area. An AZ is one or more isolated data centers inside that Region.
</details>

<details>
<summary>Why deploy across multiple AZs?</summary>

For high availability. If one AZ fails, the application can continue running in another.
</details>

<details>
<summary>Does a multi-AZ setup protect against a full Region failure?</summary>

No. For that, you need a multi-Region design.
</details>

---

## 6. Quick Practice ✍️

1. Is `us-east-1` a Region or an AZ?
2. Is `us-east-1a` a Region or an AZ?
3. Your users are in India, with no special compliance needs. Which Region from the table would you check first?

<details>
<summary>Show answers</summary>

1. Region
2. AZ
3. Mumbai (`ap-south-1`), because it is likely to give lower latency
</details>

---

## 📌 Remember This

- **Region** = geographic area
- **AZ** = isolated data center or group of data centers
- **Edge location** = content close to users
- Multiple AZs = **high availability**

⬅️ **Previous:** Part 1: Cloud Computing Concepts
➡️ **Next:** Part 3: Introduction to EC2


**Teaching tip:** Open the AWS Console and show the Region selector in the top navigation bar. Then ask, "If you create a server in Mumbai and switch to Ireland, will you see it in the EC2 list?" The answer is no, and it's a very common beginner confusion.

Say **"next"** for Part 3, where students launch their first EC2 instance.

You: next

Assistant: Save this one as `03-ec2-introduction.md`:


# 🖥️ Part 3: Introduction to Amazon EC2

> 🎯 **Goal:** Explain EC2, launch a Linux instance, connect to it, and clean it up.

---

## 1. What is EC2?

**EC2 (Elastic Compute Cloud) = a virtual server you rent from AWS.**

💻 **Think of it as:** a computer in an AWS data center that you control over the internet.

---

## 2. Key Terms

| Term | Think of it as | Meaning |
|---|---|---|
| **Instance** | The computer | Your virtual server |
| **AMI** | Setup template | OS and starting software |
| **Instance type** | Computer size | CPU and memory |
| **Key pair** | Lock and key | Used for secure login |
| **Security group** | Security guard | Virtual firewall |
| **EBS volume** | Hard disk | Persistent storage |

### 🚪 Common ports

| Port | Used for |
|---|---|
| 22 | SSH (Linux login) |
| 80 | HTTP |
| 443 | HTTPS |

---

## 3. Hands-on: Launch an Instance 🚀

> 💰 Check the pricing and your account's Free Tier or credit terms before launching.

1. Sign in to the **AWS Console** and select your **Region**
2. Search for **EC2** and click **Launch instance**
3. **Name:** `my-first-server`
4. **AMI:** Amazon Linux 2023
5. **Instance type:** choose one marked **Free tier eligible**, if available
6. **Key pair:** create `my-key`, choose `.pem`, and download it
7. **Network settings:** allow SSH from **My IP**, and enable a public IP
8. **Storage:** keep the default
9. Click **Launch instance**
10. Wait for **Running** and passed status checks

> ⚠️ Never upload your `.pem` file to GitHub or share it.

---

## 4. Connect to Your Instance 🔌

Run these from the folder containing your key (macOS, Linux, or Git Bash):

```bash
chmod 400 my-key.pem
ssh -i my-key.pem ec2-user@YOUR_PUBLIC_IP
```

Type `yes` if asked to trust the host on first connection.

Now try:

```bash
whoami
hostname
cat /etc/os-release
```

Type `exit` to disconnect.

> 📝 The default username depends on the AMI. Amazon Linux uses `ec2-user`; Ubuntu uses `ubuntu`.

---

## 5. Connection Not Working? 🔧

| Error | Check first |
|---|---|
| Connection timed out | Public IP, port 22 rule, and whether your IP changed |
| Permission denied | Username and key file |
| Unprotected private key file | Run `chmod 400 my-key.pem` |

---

## 6. Stop vs Terminate

| Action | Meaning | Can you start it again? |
|---|---|---|
| **Stop** | Shut down | ✅ Yes |
| **Terminate** | Delete the instance | ❌ No |

> 💰 A stopped instance has no instance usage charge, but its EBS storage can still cost money.

### 🧹 Clean up after class

**EC2 → Instances → select instance → Instance state → Terminate (delete) instance**

Then check **Volumes** and **Elastic IPs** for leftover resources.

---

## 7. Interview Questions 💼

<details>
<summary>What is an AMI?</summary>

A template containing the OS and software configuration used to launch an instance.
</details>

<details>
<summary>What is a security group?</summary>

A stateful virtual firewall that controls inbound and outbound traffic. Stateful means responses to allowed traffic are automatically allowed.
</details>

<details>
<summary>SSH is timing out. What do you check?</summary>

Instance state, public IP, the port 22 rule, and network routing.
</details>

---

## 📌 Remember This

**AMI** = OS, **Type** = size, **Key** = login, **Security group** = firewall, **EBS** = disk

> ✅ Finished practicing? **Terminate your instance.**

⬅️ **Previous:** Part 2: AWS Regions and Availability Zones
➡️ **Next:** Part 4: Linux Architecture and File System


**Teaching tip:** Launch one instance yourself before class as a backup. If you continue straight to Part 4, keep the instances running for the Linux practice and clean up at the end.

Say **"next"** for Part 4, the final part.

You: next

Assistant: Save this one as `04-linux-basics.md`:


# 🐧 Part 4: Linux Architecture, Distributions, and File System

> 🎯 **Goal:** Explain how Linux works, name common distributions, and find your way around the file system.

---

## 1. Why Learn Linux?

Most cloud servers, containers, and DevOps tools run on Linux.

---

## 2. Linux Architecture

🍽️ **Think of a restaurant:**

| Layer | Restaurant | Job |
|---|---|---|
| **User / Applications** | Customer | Asks for something |
| **Shell** | Waiter | Takes your commands |
| **Kernel** | Kitchen manager | Controls hardware and resources |
| **Hardware** | Kitchen equipment | CPU, memory, disk |

```text
User → Shell → Kernel → Hardware
```

> 📝 This is simplified. Applications can also talk to the kernel without using a shell.

---

## 3. Linux Distributions

**Distribution (distro) = Linux kernel + tools + package manager**

🍦 Same base, different flavors.

| Distro | Package manager | Common use |
|---|---|---|
| Ubuntu | `apt` | Servers, desktops |
| Debian | `apt` | Stable servers |
| RHEL | `dnf` | Enterprise |
| Amazon Linux 2023 | `dnf` | AWS |
| Alpine | `apk` | Small containers |

---

## 4. File System Hierarchy 🌳

Everything starts from **`/`**, called the **root directory**.

```text
/
├── home
├── root
├── etc
├── var
├── tmp
├── usr
├── opt
└── dev
```

| Directory | Contains | Memory trick |
|---|---|---|
| `/home` | Users' personal files | Your home |
| `/root` | Root user's home | Admin's home |
| `/etc` | Configuration files | **E**dit **T**he **C**onfig |
| `/var` | Logs and changing data | **Var**iable |
| `/tmp` | Temporary files | **Temp**orary |
| `/usr` | Installed programs and libraries | Software |
| `/opt` | Optional third-party software | **Opt**ional |
| `/dev` | Device files | **Dev**ices |

> ⚠️ `/` is the top of the file system. `/root` is the root user's home. They are different!

---

## 5. Hands-on Practice ⌨️

Run these on your EC2 instance:

```bash
uname -r                # Kernel version
cat /etc/os-release     # Distribution
echo $SHELL             # Your default shell
pwd                     # Current directory
ls /                    # Top-level directories
cd /var/log             # Go to the logs directory
ls                      # List files
cd ~                    # Return home
```

---

## 6. Interview Questions 💼

<details>
<summary>What is the difference between the kernel and the shell?</summary>

The kernel manages hardware and system resources. The shell accepts and runs user commands.
</details>

<details>
<summary>Where are configuration files and logs usually stored?</summary>

System configuration is usually in `/etc`, and logs are usually in `/var/log`.
</details>

<details>
<summary>What is a Linux distribution?</summary>

An operating system built from the Linux kernel, tools, and usually a package manager.
</details>

---

## 7. Quick Practice ✍️

1. Where would you look for logs?
2. Which package manager does Ubuntu use?
3. Which command shows your current directory?

<details>
<summary>Show answers</summary>

1. `/var/log`
2. `apt`
3. `pwd`
</details>

---

## 📌 Remember This

- **Kernel** = manages hardware, **Shell** = takes commands
- **Distro** = kernel + tools
- `/etc` = config, `/var/log` = logs, `/home` = users

> 🧹 Finished? Type `exit`, then **terminate your EC2 instance**.

⬅️ **Previous:** Part 3: Introduction to EC2
🎉 **Session complete!**
