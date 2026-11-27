# Automated Server Configuration and Web Server Deployment Using Ansible

## Project Overview
This project demonstrates automated server configuration and Apache web server deployment using Ansible on AWS EC2 instances.

Ansible automates Apache installation, configuration, and website deployment across multiple Ubuntu servers.

## Architecture

- 1 Ansible Controller
- 2 Managed EC2 Instances
- SSH-based communication
- Apache Web Server

## Technologies Used

- AWS EC2
- Ubuntu Linux
- Ansible
- YAML
- Apache2
- Jinja2 Templates
- Git and GitHub

## Project Structure

```text
ansible-project/
├── apache-install.yml
├── deploy-website.yml
├── deploy-template.yml
├── index.html
├── index.html.j2
├── inventory.example
├── .gitignore
└── README.md
```

## Implementation Steps

1. Launched three Ubuntu EC2 instances.
2. Installed Ansible on the Controller.
3. Configured passwordless SSH authentication.
4. Created an inventory file for managed nodes.
5. Automated Apache installation using Ansible playbooks.
6. Deployed a customized HTML website on both servers.
7. Used Jinja2 templates to display server-specific information.
8. Verified successful website deployment.
9. Uploaded project files to GitHub.

## Verification

Both managed servers successfully hosted the customized website.

- Node1: Apache active
- Node2: Apache active
- Website deployment: Successful

## How to Run

Clone the repository:

```bash
git clone https://github.com/dhepedipti/ansible-automated-server-configuration.git
```

Navigate to the project:

```bash
cd ansible-automated-server-configuration
```

Create your own inventory file using `inventory.example` and replace the placeholder IP addresses with your EC2 private IP addresses.

Test connectivity:

```bash
ansible -i inventory webservers -m ping
```

Install Apache:

```bash
ansible-playbook -i inventory apache-install.yml
```

Deploy website:

```bash
ansible-playbook -i inventory deploy-website.yml
```

Deploy using Jinja2 template:

```bash
ansible-playbook -i inventory deploy-template.yml
```

## Author

**Dipti Bapusaheb Dhepe**

GitHub: https://github.com/dhepedipti
