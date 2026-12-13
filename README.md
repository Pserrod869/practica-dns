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

## 3. Zona directa (`db.pablo.test`)

Zona declarada en `named.conf.local` con transferencia permitida solo a `ns2` (`192.168.57.11`). Registros añadidos:
* **NS**: `ns1` y `ns2`.
* **A**: `ns1` (`.10`), `ns2` (`.11`), `server1` (`.100`), `server2` (`.101`) y `mail` (`.102`).
* **CNAME**: `www` -> `server1.pablo.test`.
* **MX**: `mail.pablo.test` (prioridad `10`).

## 4. Zona inversa y servidor secundario (`ns2`)

* **Zona inversa (`db.192.168.57`)**: Configurada en `ns1` para `57.168.192.in-addr.arpa` con los registros `PTR` correspondientes (`.10`, `.11`, `.100`, `.101` y `.102`) y transferencia permitida solo a `192.168.57.11`.
* **Servidor secundario (`ns2`)**: Configurado como `type slave` en `named.conf.local` apuntando al maestro `192.168.57.10` para replicar ambas zonas.