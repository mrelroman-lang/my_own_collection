# Ansible Collection - my_own_namespace.yandex_cloud_elk

Коллекция Ansible для настройки ELK-конфигурации в Yandex Cloud с использованием собственного модуля и роли.

## Содержание

- `plugins/modules/my_own_module.py` — кастомный модуль для создания конфигурационных файлов.
- `roles/yandex_elk_config` — роль для применения конфигурации через модуль.

## Требования

- Ansible Core ≥ 2.12
- Python ≥ 3.8

## Установка

### Из Galaxy (после публикации)

```bash
ansible-galaxy collection install my_own_namespace.yandex_cloud_elk
```

### Локально из архива
```bash
ansible-galaxy collection install ./my_own_namespace-yandex_cloud_elk-1.0.0.tar.gz
```

## Использование
### Пример playbook
yaml
- hosts: localhost
  tasks:
    - name: Configure ELK config file
      ansible.builtin.include_role:
        name: yandex_elk_config
      vars:
        elk_config_path: "/etc/elk/config.yml"
        elk_config_content: "mode: production\nlevel: info"
        elk_config_mode: "0644"

## Модуль: my_own_module
Создаёт файл по указанному пути с заданным содержимым и правами доступа.

### Параметры
path (required, str) — путь к файлу.
content (required, str) — содержимое файла.
mode (optional, str, default="0644") — права доступа в восьмеричном формате.

### Пример
yaml
- name: Create config file
  my_own_namespace.yandex_cloud_elk.my_own_module:
    path: /tmp/test.txt
    content: "ПрЮвет волку!"
    mode: "0600"

## Роль: yandex_elk_config
Роль оборачивает вызов my_own_module и предоставляет значения по умолчанию для всех параметров.

### Переменные по умолчанию
См. roles/yandex_elk_config/defaults/main.yml.

## Лицензия
GPL-3.0+ (см. COPYING).

## Контакты и Issues
Issues: https://github.com/mrelroman-lang/my_own_namespace.yandex_cloud_elk/issues
Pull requests приветствуются.
