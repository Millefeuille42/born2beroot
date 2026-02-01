*This project has been created as part
of the 42 curriculum by mlabouri*

## Description
**Born2beroot** is a system administration project that serves as an introduction to virtualization and server configuration. The goal is to set up a secure, minimal server using **Rocky Linux / Debian** on a virtual machine.

This project involves installing the OS without a graphical interface (GUI), partitioning disks using LVM (Logical Volume Manager), implementing strict security policies, as well as creating a monitoring script fetching various system resources and displaying them to all users with the `wall` command. It creates a robust environment by configuring SSH access, firewalls, strict password rules, and automated monitoring scripts, adhering to enterprise-level standards.

## Instructions

### 1. Signature Control
To verify the virtual machine VDI signature, use the command: `shasum b2br.qcow2`. Compare it with `signature.txt` to make sure the downloaded VDI corresponds.

### 2. Execution
The server is designed to run in a headless environment. To access the machine:
1.  Ensure the VM is running.
2.  Connect via SSH from your host terminal using the command: `ssh mlabouri42@localhost -p 4242`
3.  **Monitoring:** The monitoring script is located at `/opt/monitoring.sh` and runs every 10 minutes via a `systemd` timer and service. You can trigger it manually with: `sudo systemctl start monitoring`

### 3. Passwords and Services
#### Services
- SSH running on port `4242`  
- Wordpress and Adminer served by Lighttpd on port `80`
- Cockpit  (monitoring tool) running on port `9090`
- Grafana (metrics tool) running on port `3000`
#### Passwords
- **luks**: mlabouri42  
- **root**: Patatedeter42  
- **user**: Pommedeter42  

## Resources
* **[Rocky Linux Documentation and forum](https://forums.rockylinux.org/t/use-non-standard-port-for-ssh-logins/12154):** Official docs for package management (`dnf`) and system configuration.
* **[RedHat SELinux documentation](https://docs.redhat.com/fr/documentation/red_hat_enterprise_linux/7/html-single/selinux_users_and_administrators_guide/index#sect-Security-Enhanced_Linux-Working_with_SELinux-Main_Configuration_File):** "SELinux User's and Administrator's Guide"
* **[Server World](https://www.server-world.info/en/note?os=Rocky_Linux_8&p=pam&f=1):** PAM and other password related configuration
* **[RedHat LVM documentation](https://docs.redhat.com/fr/documentation/red_hat_enterprise_linux/6/html/logical_volume_manager_administration/index):** "Logical Volume Manager Administration".

### AI Usage
AI tools were used in this project only for proofreading of the README file. Previously acquired knownledge can have been made with the help of AI but is out of scope of this project.

## Project Description

### Hypervisor Choice: XCP-ng
Unlike the standard subject recommendation (VirtualBox/UTM), this project was realized using **XCP-ng**.
* **Context:** As a **Hypervisor Engineer at Vates**, I utilized XCP-ng (developed by Vates) to leverage a true enterprise-grade virtualization environment.
* **Reasoning:** Using a Type 1 hypervisor provides a more realistic server environment compared to desktop virtualization tools. It offers better performance, direct hardware access, and aligns with the professional standards of my role.

### Operating System Choice: Rocky Linux
For this project, **Rocky Linux** was selected over Debian.
* **Reasoning:** Rocky Linux is a downstream rebuild of Red Hat Enterprise Linux (RHEL). It offers binary compatibility with RHEL, making it an excellent choice for learning enterprise-standard system administration.
* **Pros:**
    * **Enterprise Stability:** extremely stable and reliable, identical to RHEL.
    * **Industry Standard:** widely used in corporate environments; learning it adds high professional value.
    * **Security:** Comes with "secure-by-default" features (SELinux enabled).
* **Cons:**
    * **Package Manager:** Uses `dnf`/`yum` instead of `apt`, which may be less familiar to beginners.
    * **Complexity:** Stricter default security settings can make initial configuration slightly more complex than Debian.

### Design Choices
* **Partitioning:** The usage of a complex partition system leverages LVM's dynamic resizing to expand needed partitions on the fly by adding a VDI to the VM and adding the PV to the VG. 
* **Systemd:** Extensive usage of `systemd` have been made for managing startup services and repeated tasks.

### Comparisons

#### Debian vs Rocky Linux
| Feature | Debian | Rocky Linux |
| :--- | :--- | :--- |
| **Family** | Debian-based (Parent of Ubuntu, Kali) | RHEL-based (CentOS successor) |
| **Package Manager** | `apt` / `dpkg` | `dnf` / `rpm` |
| **Release Model** | Distinct Stable, Testing, Unstable branches | Point releases following RHEL (LTS focus) |
| **Philosophy** | Community-driven, "Universal OS" | Enterprise-focused, 1:1 RHEL binary compatible |
| **Use Case** | General purpose, web servers, desktops | Enterprise servers, high-performance computing, accent on security |

#### AppArmor vs SELinux
| Feature | AppArmor (Application Armor) | SELinux (Security-Enhanced Linux) |
| :--- | :--- | :--- |
| **Model** | **Path-based:** Profiles are attached to file paths (e.g., `/usr/bin/nginx`). | **Label-based:** Every file/process has a tag (context). Rules strictly define interaction between tags. |
| **Default OS** | Debian, Ubuntu, SUSE | Rocky, RHEL, Fedora, CentOS |
| **Granularity** | Coarser; easier to write profiles for specific apps. | Extremely fine-grained; controls every kernel-level system call. |
| **Ease of Use** | High; human-readable config files. | Low; steep learning curve, complex troubleshooting. |

#### UFW vs firewalld
| Feature | UFW (Uncomplicated Firewall) | firewalld |
| :--- | :--- | :--- |
| **Interface** | Command-line wrapper for `iptables`/`nftables`. | Dynamic daemon manager for `nftables`. |
| **Philosophy** | **Simplicity:** Designed to make firewall config easy for beginners (e.g., `ufw allow ssh`). | **Flexibility:** Zone-based architecture (Public, Home, Work) allowing different rules for different connections. |
| **Default OS** | Ubuntu / Debian | Rocky / RHEL / Fedora |
| **Dynamic** | Typically static (reload required for some changes). | Fully dynamic (changes apply instantly without breaking connections). |


#### Type 1 (Bare Metal) vs. Type 2 (Hosted) Hypervisors
| Feature | Type 1 Hypervisor (e.g., XCP-ng, ESXi) | Type 2 Hypervisor (e.g., VirtualBox, UTM) |
| :--- | :--- | :--- |
| **Architecture** | Installs directly on the physical hardware (Bare Metal). No underlying OS is required. | Installs as an application *on top* of an existing Host OS (Windows, macOS, Linux). |
| **Performance** | **High:** Direct access to hardware resources (CPU, RAM, I/O) with minimal overhead. | **Lower:** Resources must pass through the Host OS, creating latency and overhead. |
| **Security** | **High:** Smaller attack surface. No Host OS vulnerabilities to exploit. | **Lower:** Vulnerable to attacks targeting the Host OS. |
| **Management** | Managed remotely via a management console (e.g., Xen Orchestra) or CLI. | Managed locally via a GUI application on the user's desktop. |
| **Use Case** | Enterprise servers, Data Centers, Cloud infrastructure, production environments. | Local development, testing, education, running a second OS on a laptop. |

