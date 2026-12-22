# Infrastructure Monitoring with Nagios Core and NRPE

[![ShellCheck](https://github.com/AbdullahDawii/infra-monitoring-nagios/actions/workflows/shellcheck.yml/badge.svg)](https://github.com/AbdullahDawii/infra-monitoring-nagios/actions/workflows/shellcheck.yml)

A 6-VM lab (Vagrant + VirtualBox) where a **Nagios Core** server monitors a multi-tier web stack.
Every VM is provisioned by a shell script, so the whole lab comes up with one command.

<img width="1910" height="1029" alt="Nagios dashboard" src="https://github.com/user-attachments/assets/9dcea924-efb6-4fe7-b533-52e8efc75a73" />

## Lab layout

| VM | IP | OS | Role | Provision script |
|---|---|---|---|---|
| nagios | 192.168.56.10 | CentOS Stream 9 | Nagios Core + NRPE + httpd | `nagios.sh` |
| web01 | 192.168.56.11 | Ubuntu 22.04 | Nginx reverse proxy | `nginx.sh` |
| app01 | 192.168.56.12 | CentOS Stream 9 | Tomcat | `tomcat.sh` |
| rmq01 | 192.168.56.13 | CentOS Stream 9 | RabbitMQ | `rabbitmq.sh` |
| mc01 | 192.168.56.14 | CentOS Stream 9 | Memcached | `memcached.sh` |
| db01 | 192.168.56.15 | CentOS Stream 9 | MariaDB | `mariadb.sh` |

## Run it

```bash
vagrant plugin install vagrant-hostmanager
vagrant up
# Nagios UI: http://192.168.56.10/nagios
```

Stop and clean up:

```bash
vagrant destroy -f
```

## What is monitored today

- Host availability (`check_ping`) for all 5 application VMs, every 5 minutes, 24x7.
- NRPE is installed and ready for remote checks.

## Next steps

- [ ] NRPE checks for CPU load, memory and disk on every VM
- [ ] Service checks: HTTP on web01, Tomcat on app01, MariaDB on db01, RabbitMQ on rmq01
- [ ] Email or Telegram notifications

## References

- [Nagios Core documentation](https://www.nagios.org/documentation/)
- [NRPE](https://www.nagios.org/projects/nrpe/)
