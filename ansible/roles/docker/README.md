# Docker
Эта роль устанавливает Docker на различные операционные системы семейства RedHat.


## Переменные

- `docker_service_state`: состояние сервиса Docker (по умолчанию: started)
- `docker_service_enabled`: автозапуск Docker (по умолчанию: true)
- `docker_python_packages`: Python пакеты для Docker SDK
- `docker_daemon_config`: конфигурация Docker daemon

## Требования

- Ansible 2.9+
- Python 3 (для RedHat семейства)

## Tested on:
- **RedHat family**: CentOS 9, AlmaLinux 9
- **Debian family**: Debian 12, Ubuntu 24.04-lts
