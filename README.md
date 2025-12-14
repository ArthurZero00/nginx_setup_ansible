# Ansible Nginx Deployment Playbook

An Ansible playbook for automated deployment and configuration of Nginx web servers.

## Features

- Automated Nginx installation
- Configurable site deployment with Jinja2 templates
- SSL/TLS support (optional)
- Idempotent playbook execution
- Role-based organization following Ansible best practices

## Project Structure

```
.
├── ansible.cfg              # Ansible configuration
├── inventory.ini            # Inventory file (update with your servers)
├── nginx_playbook.yml       # Main playbook
├── group_vars/
│   └── webservers.yml       # Group variables for web servers
└── roles/
    └── nginx/
        ├── defaults/
        │   └── main.yml     # Default variables
        ├── handlers/
        │   └── main.yml     # Service handlers
        ├── tasks/
        │   └── main.yml     # Main tasks
        └── templates/
            ├── nginx.conf.j2    # Main Nginx configuration template
            └── site.conf.j2     # Site configuration template
```

## Prerequisites

- Ansible 2.9 or higher
- SSH access to target servers
- Python 3 on target servers
- Sudo/root privileges on target servers

## Setup

1. **Configure Inventory**

   Edit `inventory.ini` and add your server IPs or hostnames:

   ```ini
   [webservers]
   web-server-1 ansible_host=192.168.1.20 ansible_user=ubuntu
   web-server-2 ansible_host=192.168.1.21 ansible_user=ubuntu
   ```

2. **Configure SSH Access**

   Edit `ansible.cfg` and uncomment/update the `private_key_file` line with your SSH key path:

   ```ini
   private_key_file = ~/.ssh/your_private_key
   ```

   Alternatively, use SSH agent forwarding or configure SSH keys in your `~/.ssh/config`.

3. **Configure Variables**

   Edit `group_vars/webservers.yml` to customize your site configuration:

   ```yaml
   site_name: example.com
   site_aliases: www.example.com
   site_root: /var/www/example.com/html
   enable_ssl: false
   ssl_cert: /etc/nginx/ssl/example.crt
   ssl_key: /etc/nginx/ssl/example.key
   ```

## Usage

Run the playbook:

```bash
ansible-playbook nginx_playbook.yml
```

Run with verbose output:

```bash
ansible-playbook nginx_playbook.yml -v
```

Run against specific hosts:

```bash
ansible-playbook nginx_playbook.yml --limit webservers
```

## Variables

### Group Variables (`group_vars/webservers.yml`)

- `site_name`: Primary domain name
- `site_aliases`: Additional domain aliases (space-separated)
- `site_root`: Document root directory
- `enable_ssl`: Enable SSL/TLS (true/false)
- `ssl_cert`: Path to SSL certificate file
- `ssl_key`: Path to SSL private key file

### Default Variables (`roles/nginx/defaults/main.yml`)

These can be overridden in `group_vars/webservers.yml` or via command-line.

## What This Playbook Does

1. Installs Nginx using the system package manager
2. Deploys the main Nginx configuration file
3. Creates and deploys site-specific configuration
4. Enables the site configuration
5. Ensures Nginx service is running and enabled on boot

## Customization

### Adding Multiple Sites

To deploy multiple sites, you can:

1. Create additional group variable files
2. Use Ansible loops in the playbook
3. Create separate playbooks for different sites

### SSL Configuration

When `enable_ssl: true`, ensure your SSL certificate and key files exist on the target server before running the playbook, or add tasks to generate/copy them.

## License

This project is provided as-is for educational and demonstration purposes.

