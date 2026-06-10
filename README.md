Linux Hardening Lab
Overview
This project demonstrates a practical Linux hardening exercise performed on a Red Hat Enterprise Linux (RHEL) virtual machine. The objective was to apply security best practices to reduce the system’s attack surface, enforce the principle of least privilege, and strengthen authentication and access controls.
The lab documents the hardening process, validation steps, and supporting evidence through terminal screenshots.
 
⸻
 
Objectives
* Implement secure user and group management
* Apply least privilege to sensitive directories
* Harden SSH configuration using drop-in configuration files
* Review and improve firewall rules
* Configure password policy defaults
* Validate configuration changes and system state
 
⸻
 
Technologies Used
* Red Hat Enterprise Linux (RHEL)
* Linux CLI
* OpenSSH
* firewalld
* Vim
* Systemd
* Git & GitHub
 
⸻
 
Hardening Measures Implemented
User and Group Management
* Created a dedicated socops security group
* Created a socanalyst user
* Assigned the user to the socops group
Directory Security
* Created a protected /soc_data directory
* Assigned ownership to socanalyst:socops
* Applied 750 permissions to enforce the Principle of Least Privilege
SSH Hardening
Instead of modifying the default sshd_config directly, a custom drop-in configuration file was created under:
/etc/ssh/sshd_config.d/99-hardening.conf
The following security controls were implemented:
PermitRootLogin no
MaxAuthTries 3
Configuration changes were validated using:
sshd -t
before confirming the SSH service remained operational.
Firewall Review
The firewall configuration was audited using firewall-cmd.
During the review:
* Verified that SSH access remained enabled
* Confirmed that TCP port 8000 was intentionally preserved for Splunk Web
* Removed the unused cockpit service rule to reduce the attack surface
Password Policy
Reviewed and configured password aging policies through:
* /etc/login.defs
* chage
to enforce secure default password expiration settings.
 
⸻
 
Security Principles Demonstrated
* Principle of Least Privilege
* Principle of Least Functionality
* Secure Configuration Management
* Defense in Depth
* Attack Surface Reduction
 
⸻
 
Screenshots
1. User, Group, and Directory Configuration
Demonstrates:
* User creation
* Group creation
* Group membership
* Directory ownership
* Secure permissions
2. SSH Hardening
Demonstrates:
* Drop-in configuration
* SSH validation
* Running service verification
3. Firewall Hardening
Demonstrates:
* Firewall review
* Removal of unnecessary services
* Validation of required services
4. Password Policy Review
Demonstrates:
* Default password policy configuration
* User password aging verification
 
⸻
 
Skills Demonstrated
* Linux Administration
* System Hardening
* SSH Configuration
* Firewall Management
* User and Group Management
* File Permissions
* Password Policy Management
* Security Best Practices
* Configuration Validation
 
⸻
 
Future Improvements
* Integrate SELinux policy customization
* Implement centralized logging and monitoring
* Configure auditd rules for privileged actions
* Automate hardening tasks with Ansible
* Apply CIS Benchmark recommendations
 
⸻ 
 
Author
Computer Science graduate with a focus on cybersecurity, Linux administration, detection engineering, and security automation.
 
----
