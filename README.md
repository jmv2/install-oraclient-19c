# Oracle Client 19c en Oracle Linux 8

Role de Ansible para Oracle Linux 8 que instala Oracle Client 19.3.0.0.0 y
prepara la base para Informatica PowerCenter 10.5.8. Los dos componentes son
independientes y se activan por variables; ambos vienen activos por defecto.

## Que hace

### Oracle Client (`oracle_client_install`)

- Instala los paquetes requeridos con `/usr/bin/dnf`.
- Crea los grupos `oinstall` y `dba`, y el usuario `oracle`.
- Configura `ORACLE_HOME`, `ORACLE_BASE`, `LD_LIBRARY_PATH`, `PATH` y
  `TNS_ADMIN` en el `.bash_profile` del usuario.
- Crea `oracle_base`, `oracle_home`, el inventario y el staging temporal.
- Descarga y descomprime `LINUX.X64_193000_client.zip` desde `oci_installer_url`.
- Genera el response file y ejecuta `runInstaller` en modo silencioso.
- Ejecuta los scripts `root.sh` cuando corresponde y crea `network/admin`.
- Es idempotente: si existe `oracle_home/bin/sqlplus`, omite la instalacion.

### Base PowerCenter (`oracle_client_powercenter_base`)

- Configura `nofile` en `64000` (soft y hard) para `infapwc`.
- Crea `pwc_home` y el directorio del instalador.
- Instala solo los paquetes de PowerCenter que falten.
- Configura `LANG`, `LC_ALL` y las variables de Oracle en el `.bash_profile`.
- Descarga el instalador de PowerCenter con las credenciales indicadas.
- Asume que el usuario `infapwc` ya existe; no lo crea.

## Requisitos

- Oracle Linux 8.
- Acceso SSH con `sudo`.
- Python 3.9 en los hosts administrados.
- `oci_installer_url` accesible desde los hosts.
- Usuario `infapwc` creado (solo para el componente PowerCenter).

## Variables

Los valores configurables estan en `defaults/main.yml`.

| Variable | Default | Descripcion |
| --- | --- | --- |
| `oracle_client_install` | `true` | Activa la instalacion de Oracle Client. |
| `oracle_client_powercenter_base` | `true` | Activa la base de PowerCenter. |
| `oracle_base` | `/u01/home/app/Oracle` | `ORACLE_BASE`. |
| `oracle_home` | `{{ oracle_base }}/product/{{ oracle_client_version }}/{{ oracle_client_home_name }}` | `ORACLE_HOME` derivado. |
| `oracle_user` | `oracle` | Usuario de Oracle. |
| `pwc_user` | `infapwc` | Usuario de PowerCenter. |
| `pwc_home` | `/u01/home/app/powercen/Informatica` | Base de PowerCenter. |
| `pwc_version` | `10.5.8` | Version de PowerCenter. |

Variables obligatorias (sin valor real en los defaults):

| Variable | Descripcion |
| --- | --- |
| `oci_installer_url` | URL preautenticada de `LINUX.X64_193000_client.zip`. |
| `pwc_download_user` | Usuario de descarga de Informatica. |
| `pwc_download_password` | Clave de descarga de Informatica. |

Se pasan desde el playbook consumidor con `vars`, `vars_files` o
`--extra-vars`. No las publiques en el repositorio.

## Uso

Este repositorio es el role. El playbook consumidor se crea fuera de este
directorio y debe resolver el role con el nombre `oracle_client`.

Uso completo, con ambos componentes y los valores por defecto del role:

```yaml
# playbook.yml
- hosts: all
  become: true
  vars:
    oci_installer_url: https://url-preautenticada/LINUX.X64_193000_client.zip
    pwc_download_user: usuario
    pwc_download_password: clave
  roles:
    - role: oracle_client
```

```bash
ansible-playbook -i inventory.yml playbook.yml
```

Si solo se necesita un componente, se sobreescribe su flag:

```yaml
  roles:
    - role: oracle_client
      vars:
        oracle_client_powercenter_base: false   # solo Oracle Client
```

Para solo la base de PowerCenter usa `oracle_client_install: false`.

Tambien se puede limitar la ejecucion con tags:

```bash
ansible-playbook -i inventory.yml playbook.yml --tags oracle_client
ansible-playbook -i inventory.yml playbook.yml --tags powercenter
```

## Notas

- En OL8 los bindings de DNF no estan disponibles para Python 3.9; por eso se
  usa `/usr/bin/dnf` directamente.
- `oracle_home` y `pwc_binarios` se derivan de `oracle_base` y `pwc_home` para
  evitar rutas duplicadas.
- `inventory.example.yml` y `download.example.yml` sirven de referencia para el
  entorno local. `inventory.yml` y `download.local.yml` estan fuera de Git.
- Detalle de arquitectura y flujo de tareas en `ARCHITECTURE.md`.
