# Ansible · Практическая работа №11

Управляющий узел: Ubuntu 24.04 в WSL. Управляемый узел: отдельный клон учебной VM.
На контроллере требуются `ansible-core`, `sshpass` и ключи `~/.ssh/devops_vm` и `~/.ssh/devops_vm.pub`.
Сверьте отпечаток SSH и добавьте ключ хоста в known_hosts до bootstrap.

```bash
ansible-galaxy collection install -r requirements.yml
ansible-playbook -i inventory/bootstrap.ini --ask-pass --ask-become-pass site.yml
ansible-playbook site.yml
ansible-playbook verify.yml
```

Для нового выпуска передайте `-e app_tag=<полный SHA>`.
