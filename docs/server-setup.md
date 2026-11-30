# Документация по настройке сервера `devops-vm`

## 1–9. Базовая конфигурация узла и сети

- **Управляемый узел (VM):** `devops-vm`, Ubuntu Server 24.04.5 LTS (`x86_64`), VirtualBox.
- **Сетевые интерфейсы:**
  - `enp0s3` (NAT) — исходящий доступ в интернет для установки пакетов и загрузки образов из GHCR;
  - `enp0s8` (Host-only, `192.168.56.103/24`) — управление по SSH (`22/tcp`) и доступ к веб-приложению через Nginx (`80/tcp`).
- **Базовый снимок VirtualBox:** `01-clean-install`.
- **Требования к чтению образа GHCR:** пакет `ghcr.io/samirkhamroev/devops-ci-app` переведён в публичную видимость (`Public`), поэтому на целевой VM не требуются персональные токены доступа (PAT) для `docker pull`.

## 10. Ansible

- **Расположение проекта:** `~/devops-course-2026/ansible` в файловой системе WSL (`Ubuntu-24.04`, вне `/mnt/c/...`).
- **Управляющий и управляемый узлы:**
  - Управляющий узел (`control`): WSL `Ubuntu-24.04` (пользователь `samir`, `ansible-core 2.16.3`, коллекции `ansible.posix:1.6.2`, `community.docker:4.5.0`, `community.general:9.5.0`).
  - Управляемый узел (`managed`): VM `devops-vm` (`192.168.56.103`, порт SSH `22`).
- **Inventory-файлы:**
  - `ansible/inventory/bootstrap.ini` — первичный запуск по паролю для учётной записи `student`;
  - `ansible/inventory/prod.ini` — основной inventory по умолчанию (указан в `ansible/ansible.cfg`), неинтерактивные повторные запуски по SSH-ключу для учётной записи `devops`.
- **Учётные записи bootstrap и prod:**
  - `bootstrap`: пользователь `student` (первичная настройка через `--ask-pass` и `--ask-become-pass`);
  - `prod`: пользователь `devops` с авторизацией по открытому ключу (`~/.ssh/devops_vm.pub`) и беспарольным `sudo` через `/etc/sudoers.d/devops` (после настройки парольная аутентификация SSH отключена).
- **Роли и их ответственность:**
  - `base` — проверка платформы (`Ubuntu 24.04 x86_64`), установка базовых пакетов (`python3-debian`, `python3-requests` и др.), подключение официального репозитория Docker, установка `docker-ce` и запуск службы `docker`;
  - `ssh` — создание пользователя `devops`, установка открытого SSH-ключа, настройка `sudo`, hardening SSH (`/etc/ssh/sshd_config.d/00-ansible-hardening.conf`) с handler `Restart SSH`, настройка межсетевого экрана UFW (разрешены только `22/tcp` и `80/tcp`, политика `deny incoming`);
  - `nginx` — установка `nginx`, развёртывание шаблона reverse proxy (`80` → `127.0.0.1:5000`), отключение сайта `default`, включение сайта `devops-ci-app`, валидация `nginx -t` и перезагрузка;
  - `app` — добавление `devops` в группу `docker`, загрузка образа из GHCR по полному SHA, запуск контейнера `devops-ci-app` с публикацией порта только на loopback (`127.0.0.1:5000:5000`) и ожидание готовности `/health`.
- **Образ и параметры развёртывания:**
  - **Адрес образа GHCR:** `ghcr.io/samirkhamroev/devops-ci-app` (публичный доступ на чтение);
  - **Полный SHA (переменная `app_tag`):** `fd54d41eea7d80c4db9ef1702cbebd8ecc18033c`;
  - **Порт контейнера:** внутренний `5000`, опубликован на хосте VM как `127.0.0.1:5000` (доступ извне только через Nginx на порту `80`);
  - **Health endpoint:** `http://127.0.0.1:5000/health` (внутренний на VM) и `http://192.168.56.103/health` (внешний через Nginx), ожидаемый ответ HTTP `200` и `{"status":"ok"}`.
- **Команды запуска и аудита (из каталога `~/devops-course-2026/ansible`):**
  - **Первичный запуск (bootstrap):**
    `ansible-playbook -i inventory/bootstrap.ini site.yml --ask-pass --ask-become-pass`
  - **Повторный запуск и восстановление конфигурации (prod):**
    `ansible-playbook site.yml`
  - **Read-only аудит состояния (без внесения изменений):**
    `ansible-playbook verify.yml`
