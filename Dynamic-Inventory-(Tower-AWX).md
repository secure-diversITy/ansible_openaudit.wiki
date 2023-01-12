# Dynamic Inventory in AWX/Tower

While it is recommended to encrypt your credentials for accessing the Open-AudIT API when using "pure" Ansible this is not possible when using AWX / Tower (at least I haven't found a way).

No worries, using a dynamic inventory AWX/Tower is still possible but the credentials will be stored in AWX/Tower instead.

_Hint: Even when a vault could be used here it is likely not useful: think of a password change which then would require to update any repo containing that encrypted password. When using the following approach this is just a single place to change instead._

# Plugin documentation

To see all available options and their meaning:

`ansible-doc -t inventory sedi.openaudit.inventory`

# Git repo / AWX project

Example structure of a git repository supporting dynamic inventory with AWX/Tower:

~~~
collections/
  requirements.yml*
roles/
  abc..
ansible.cfg
inventory.oa.yml*
playbook.yml
~~~

_(*) marks mandatory files_

### Mandatory: `collections/requirements.yml`

stable version:

```yaml
collections:
    - sedi.openaudit
```

development/testing/unstable version:

```yaml
collections:
    - name: https://github.com/secure-diversITy/ansible_openaudit
      type: git
      version: dev
```

### Optional: `ansible.cfg`

AWX/Tower is smart enough to figure out the right plugin when the inventory file is configured properly (see above) but if you want to add one the following is the bare minimum:

~~~
# script is used by Tower/AWX template run
# ini might be used for static hosts
# sedi.openaudit.inventory should be obvious

[inventory]
enable_plugins = sedi.openaudit.inventory, ini, script
~~~

### Mandatory: inventory file

Example inventory file ( e.g. named: `inventory.openaudit.yaml`):

~~~
plugin: sedi.openaudit.inventory

oa_api_server: openaudit.myserver.com
oa_api_proto: https
verify_certs: False

oa_fieldsTranslate:
    cmdb_foo: 7
    myvar_for_ansible: 13
    my_other_var: 21

groups:
    edge_devices: "'edge' in inventory_hostname"
    backup_servers: inventory_hostname.startswith('backup')
    non_gigabyte_devices: cmdb_manufacturer.upper() != "GIGABYTE"

keyed_groups:
    - prefix: FAI_profile
      key: cmdb_fai_profile
    - prefix: VENDOR
      key: cmdb_manufacturer.lower()

compose:
   ansible_host: cmdb_ip

~~~

Check [Variables](Variables) for details regarding the meaning of `oa_fieldsTranslate` and the plugin documentation for the rest.