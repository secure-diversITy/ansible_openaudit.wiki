## Uninstall

1. `rm -rf <collection-path>/ansible_collections/sedi/openaudit/` <br/>(e.g. on linux `<collection-path>` is `~/.ansible/collections`). <br/>If you specified a non-standard path in the installation step choose that path, obviously.
1. remove `sedi.openaudit.inventory` from the `[inventory]` stanza of your ansible.cfg (if previously added)

## Upgrade

Option a:

1. force install with `ansible-galaxy collection install --force-with-deps`

Option b (recommended):

1. Follow topic "Uninstall" _(but skip step-2, i.e skip the ansible.cfg removal)_
1. Follow topic [Install](Setup#step-1-install)