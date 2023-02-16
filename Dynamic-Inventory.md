# Dynamic Inventory

The main advantage of using a dynamic inventory is you can totally or partially get rid of static host files. This plugin connects to your Open-AudIT instance and collects all hostnames + any other information you have stored with that host, saving them as Ansible host variables.

This plugin can be used directly in "pure" Ansible (i.e. on the CLI) or within [AWX](https://www.ansible.com/community/awx-project) / Redhat [Automation Controller](https://www.ansible.com/products/controller) (formerly Ansible Tower). <br/>
Note: Redhat has [renamed](https://www.redhat.com/en/about/press-releases/red-hat-ansible-automation-platform-2-drives-cloud-native-automation-and-helps-developers-become-automators) _Ansible Tower_ to Redhat _Automation Controller_. _AWX_ is still the open sourced base for that. All these are supported though.

The inventory plugin accepts and parses files when ending in:

- `openaudit.yaml`
- `openaudit.yml`
- `oa.yaml`
- `oa.yml`

`sedi.openaudit.inventory` is also available as Ansible-like documentation: [here](https://secure-diversity.github.io/openaudit/collections/sedi/openaudit/inventory_inventory.html#ansible-collections-sedi-openaudit-inventory-inventory)

### Configure pure Ansible / CLI

Go on [here](Dynamic-Inventory-(pure-CLI))

### Configure AWX/Tower/Automation Controller

Go on [here](Dynamic-Inventory-(Tower,-AWX))

