# 🧠 Born2beroot
## 📘 Overview
Born2beroot is a project from the 42 curriculum that introduces you to the basics of **system administration** by making you create your own **virtual machine** under a **strict security** and **configuration policy**.
It helps you understand how an **operating system** works, how to manage users, permissions, services, and how to secure a server properly.
## ⚙️ Project Requirements
You must create a **virtual machine (VM)** using **VirtualBox** or **UTM**, and install either:

- 🐧 **Debian** (recommended)

- 🐧 **Rocky Linux**

Then, you configure it according to specific rules that simulate real-world server setup and hardening.
## 🧩 Main Objectives
- Install and configure a **secure operating system**.

- Set up a **partitioning** scheme (using LVM).

- Implement **strong password policies**.

- **Manage** users and groups properly.

- Configure and enable **SSH with secure access**.

- Set up a **firewall** (UFW).

- Configure and monitor **system services**.

- Implement a **sudo policy with strict logging**.

- Create a **monitoring script** that displays system information in real time.

## 🛠️ Key Features
🔐 **Security**
- Strong password policy using `libpam-pwquality`.

- No root login via SSH.

- Only specific users allowed to connect through SSH.

- Firewall (UFW) enabled to restrict connections.
👥 **User Management**
- Creation of a user `<your_login>` with sudo privileges.

- Management of groups: ``user42`, `sudo`, and custom groups.

- Configuration of sudo logs in `/var/log/sudo/`
💾 Partitioning (LVM).
Logical Volume Management (LVM) is used to create flexible partitions:
```bash
/           -> root  
/home       -> user data  
/var        -> logs and variable files  
/swap       -> swap space
```
📈 **Monitoring**
A Bash script (`monitoring.sh`) runs every 10 minutes via `cron` and displays:

- OS and kernel info

- System uptime

- CPU and RAM usage

- Disk usage

- Number of active users

- IP address and MAC address

- Number of sudo commands executed
## 💻 Example Commands
```bash
# Check hostname
hostnamectl

# List users
cat /etc/passwd

# Check SSH status
sudo systemctl status ssh

# Check UFW rules
sudo ufw status verbose

# View sudo logs
cat /var/log/sudo/sudo.log
```
## 📊 Evaluation Checklist
During the evaluation, you’ll be asked to:

- Explain your choice of OS and configurations.

- Show your partitioning setup with `lsblk` or `df -h`.

- Justify your password policy.

- Demonstrate SSH and UFW configuration.

- Run your monitoring script.

- Explain how your VM ensures **security, stability, and maintainability**.
## 🧠 Key Takeaways
Born2beroot teaches you:

- How to **think like a system administrator** 🧑‍💻

- How to **secure and maintain a server** 🔒

- How to apply **Linux best practices** ⚙️

- And most importantly, how to **understand the foundation of any system** you’ll build in future projects 🚀

## 💡 Author

### 👨‍💻 ncourtoi
