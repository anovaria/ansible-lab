# ansible-lab

Progetto di apprendimento Ansible: configurazione base di host Linux (Ubuntu e Oracle Linux) da un nodo di controllo.

## Contenuto

- `site.yml`: playbook principale, richiama i role.
- `roles/baseline`: pacchetti, riga in `/etc/hosts`, fuso orario.
- `roles/motd`: `/etc/motd` da template Jinja2, con handler.
- `utente-sudo.yml`: crea un utente amministratore (password chiesta a runtime).
- `primo.yml`, `base.yml`, `aggiorna.yml`, `ntp.yml`: playbook di esercizio.

## Requisiti

- Ansible sul nodo di controllo, accesso SSH e `sudo` sugli host.
- Collection: `ansible-galaxy collection install community.general ansible.posix`

## Uso

```bash
cp inventory.example.ini inventory.ini   # poi modifica host e utenti
ansible linux -i inventory.ini -m ping
ansible-playbook -i inventory.ini site.yml --ask-become-pass --check --diff
ansible-playbook -i inventory.ini site.yml --ask-become-pass
```

Una seconda esecuzione deve dare `changed=0` (idempotenza).

## Vault (opzionale)

```bash
install -m 600 /dev/null .vault_pass        # password del vault, mai su Git
EDITOR=nano ansible-vault create group_vars/linux/vault.yml
```

In `vault.yml`: `vault_become_pass: "..."`. In `group_vars/linux/vars.yml`: `ansible_become_password: "{{ vault_become_pass }}"`. In `ansible.cfg`: `vault_password_file = .vault_pass`.

## Note

- `inventory.ini`, `.vault_pass` e `vault.yml` sono esclusi da Git (`.gitignore`).
- `host_key_checking = False` in `ansible.cfg` è accettabile solo in un lab.
- Oracle Linux 8: `htop` non è nei repository base (richiede EPEL); il role lo installa solo su Debian/Ubuntu.


