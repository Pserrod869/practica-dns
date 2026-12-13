# Práctica DNS con BIND9

Montaje de un servidor DNS primario y secundario con BIND9 en Debian 12 usando Vagrant en la red `192.168.57.0/24`.

## 1. Servidores

En el `Vagrantfile` he creado tres máquinas:
* **ns1 (`192.168.57.10`)**: Servidor DNS primario para el dominio `pablo.test`.
* **ns2 (`192.168.57.11`)**: Servidor DNS secundario.
* **cliente (`192.168.57.20`)**: Máquina para hacer pruebas y comprobar que no permite transferencias de zona.

![Estructura de carpetas del proyecto](img/img1.png)

## 2. Opciones de BIND9 (`named.conf.options`)

* **ACL `red_local`**: Solo dejo hacer consultas a `192.168.57.0/24` y `localhost`.
* **Forwarders**: Pongo `1.1.1.1` para resolver dominios externos.
* **Listen-on**: Escucha en `127.0.0.1` y en la IP de cada servidor (`.10` y `.11`).