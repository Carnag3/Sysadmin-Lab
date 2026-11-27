# Sysadmin Lab

Моя лаборатория по системному администрированию. Здесь я собираю то, что настраиваю руками: Windows Server, Active Directory, DNS, DHCP, групповые политики, Linux и виртуализацию на Hyper-V.

Цель — работа системным администратором или Junior DevOps-инженером. Всё, что описано ниже, я делал сам на стенде или на реальном оборудовании.

Параллельно веду репозиторий по DevOps: [devops-learn](https://github.com/Carnag3/devops-learn).

---

## Стенд

| Что | Значение |
|---|---|
| Гипервизор | Hyper-V |
| Серверные ОС | Windows Server 2022 Standard, Ubuntu Server 24.04 LTS |
| Домен | `amir.local` |
| Контроллер домена | `WS22-DC` |
| Клиенты | Windows 10 |
| Виртуальные сети | Default Switch, Internal Switch |
| Сеть DHCP | `192.168.10.0/24` |

---

## Linux-администрирование

Подробные заметки лежат в папке [`linux/`](linux/).

- **Пользователи и права:** `useradd`, `usermod`, `userdel`, `chmod`,
