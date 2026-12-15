
# Raspberry Pi Ansible Role

### Installing Ansible tutorial (franch)
[Installing Ansible tutorial (French)](https://blog.stephane-robert.info/docs/infra-as-code/gestion-de-configuration/ansible/)


## Installing the Raspberry Pi Role

You can install the role in your project in two ways:

**1. With ansible-galaxy:**

```bash
ansible-galaxy install -p roles themaire.raspberry_pi_configurator
```

**2. With git clone:**

```bash
git clone https://github.com/themaire/ansible-role-raspberry_pi_configurator.git roles/raspberry_pi_configurator
```

Both methods will make the role available as `raspberry_pi_configurator` in your playbooks.

### 1 — Flash the SD Card with Raspberry Pi Imager

Before flashing, set a custom password for the Pi, configure Wi-Fi (if needed), and enable SSH.

### 2 — Create an SSH Key

On the computer where you will use Ansible, create an SSH key for your future Raspberry Pi user (e.g. `nico`, change as needed):

```bash
ssh-keygen -f ~/.ssh/nico.key
```

**Important:** Put your public key in a `files/` folder **next to the playbook**, named after
the admin user (`files/<name>.key.pub`, here `files/nico.key.pub`):

```bash
mkdir -p files
cp ~/.ssh/nico.key.pub files/
```

The role looks for `files/<name>.key.pub` in its own `files/` folder first, then in this
project folder. Keep it here rather than in `roles/raspberry_pi_configurator/files/`:
the role folder is overwritten by `ansible-galaxy install --force`. A public key is not a
secret, so this file may be committed. If it is missing, the role stops with a message
naming the file to create.

Because the key does not have a default name (`id_rsa`, `id_ed25519`...), SSH will not use it
on its own: declare it for each host in `inventory.yml`
(`ansible_ssh_private_key_file: ~/.ssh/nico.key`), or in `~/.ssh/config`.
If the user already exists on the Pi, `ssh-copy-id -i ~/.ssh/nico.key.pub nico@<pi-address>`
installs the key before the first run.

After running the playbook, you will be able to connect via SSH without a password.

### 3 — Create Your Own Vault File (essential)

**This step is mandatory.** The repository does **not** ship a vault: the real
`group_vars/*/vault.yml` files are listed in `.gitignore` and never leave your computer.
You must create your own from the example file, otherwise the playbook stops on undefined
`vault_*` variables:

```bash
# 1. Copy the example into the group folder (here the "new" group)
cp group_vars/vault.yml.example group_vars/new/vault.yml

# 2. Replace every "change-me" with your own passwords
nano group_vars/new/vault.yml

# 3. Encrypt it (choose a strong vault password and keep it safe)
ansible-vault encrypt group_vars/new/vault.yml
```

Later on:

```bash
ansible-vault edit  group_vars/new/vault.yml   # change a password
ansible-vault rekey group_vars/new/vault.yml   # change the vault password
```

Never commit your vault, even encrypted, and never reuse the example passwords.
The vault only affects its own group (`new` here). The group file (`group_vars/new/new.yml`)
maps the `vault_*` variables to the role's variables.

It is recommended to declare one admin user first, and no regular users.

### 4 — Adapt the Inventory File

Edit the `inventory.yml` file. Several boards are present as examples.

### 5 — Run the Playbook

1. Connect to your fresh Raspberry Pi OS via SSH and disconnect immediately.
2. (Best option) View or run the file `demo_role_raspberrypi.sh`.
3. Enjoy!

---

## Project Structure

```
raspbian_configurator/
├── inventory.yml
├── play_configrasp.yml
├── files/
│   └── nico.key.pub        # public key of each admin user (<name>.key.pub)
├── roles/
│   └── raspberry_pi_configurator/
│       ├── defaults/
│       │   └── main.yml
│       ├── files/
│       ├── handlers/
│       ├── meta/
│       ├── tasks/
│       ├── templates/
│       └── tests/
├── group_vars/
│   ├── vault.yml.example   # template: copy it, fill it in, encrypt it
│   └── new/
│       ├── new.yml
│       └── vault.yml       # your own vault (git-ignored, create it yourself)
└── README.md
```

---

## Features

- Updates and upgrades each node.
- Installs specified packages (and Log2Ram).
- Creates admin group and users listed in `users_admin`.
- Changes hostnames using prefix and index from inventory.
- Sets GPU memory split.
- Changes timezone and locale.
- Disables HDMI to save power.
- Disables IPv6 on specified interfaces.
- Changes SSH port.
- Disallows SSH root login and empty passwords.
- Disallows SSH password authentication if an SSH key is provided.
- Allows SSH password authentication within an IP range, if specified.

### Defaults

- Updates and upgrades each node.
- Installs Log2Ram with 128MB RAM size for the log folder.
- Sets GPU memory to 16MB.
- Disables HDMI.
- Disables IPv6 on `wlan0` and `eth0`.

---

## Role Variables

```yaml
# All uncommented lines are default settings

locale: 'fr_FR.UTF-8'
timezone: 'Europe/Paris'

# Example: 'node' will result in node0, node1, node2...
#hostname_prefix: 'rpi_'

# Additional packages to install
packages:
  - git
  - tmux
  - vim
  - nmon
  - neofetch

# Changes SSH port
#ssh_port: 22

# RAM size for log2ram folder in megabytes
log2ram_size: '128'

# GPU memory split in megabytes
gpu_mem: '16' # 16, 64, 128 or 256

# Disable HDMI to save power
disable_hdmi: true

# Disable IPv6 on specified interfaces
disable_ipv6_interfaces:
  - wlan0
  - eth0

# Samba configuration
samba_packages:
  - samba-common
  - samba
  - samba-client

samba_services:
  - smbd
  # - nmbd

#samba_netbios_name: monserveur
samba_configuration_dir: /etc/samba
samba_configuration: "{{ samba_configuration_dir }}/smb.conf"
```

---

## Example Playbook

This is the playbook who use the role. You can see the vars array of 3 tasks familly you can turn on/off.

```yaml
- name: Configure some new group of one Raspberry Pi

  # Hostname or group name from the inventory file
  hosts: new
  
  # hosts: new # if you want to run the playbook on all hosts in the inventory, use 'all' instead of 'new'
  # hosts: un nom de machine ou un groupe de machines

  become: true
  gather_facts: true

  vars:
    do_mandatory: true
    do_optional: true
    do_experimental: false

  roles:
    - raspberry_pi
```

---


## Credits & Acknowledgements

This role is inspired by and based on the excellent work of [zjael/raspberry_pi](https://galaxy.ansible.com/zjael/raspberry_pi) ([GitHub repo](https://github.com/zjael/raspberry_pi)).
Many ideas, structure and best practices come from this original project—thanks to the author for sharing his work with the community!
