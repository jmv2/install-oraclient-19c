# Oracle Client 19c en Oracle Linux 8

Role de Ansible para instalar Oracle Client 19.3.0.0.0 y la configuracion base
para instalar Informatica PowerCenter en Oracle Linux 8. La instalacion utiliza
una URL preautenticada para descargar el instalador y configura Oracle Client
bajo `/u01/home/app/Oracle`.

Este repositorio **es el role**. Su raiz contiene `defaults`, `meta`, `tasks` y
`templates`; no incluye playbooks de ejecucion.

## Requisitos

- Oracle Linux 8.
- Acceso SSH con privilegios `sudo`.
- Python 3.9 instalado en los hosts administrados.
- Ansible instalado en el equipo de control.
- Archivo `LINUX.X64_193000_client.zip` disponible mediante una URL accesible
  desde los hosts administrados.
- Usuario `infapwc` creado en los hosts (solo para la base de PowerCenter).

## Preparacion

Para pruebas locales del role, crea los archivos desde los ejemplos:

```bash
cp inventory.example.yml inventory.yml
cp download.example.yml download.local.yml
```

Edita `download.local.yml` y reemplaza los valores de ejemplo:

```yaml
oci_installer_url: https://url-preautenticada/LINUX.X64_193000_client.zip
pwc_download_user: usuario
pwc_download_password: clave
```

En un repositorio consumidor, define esas mismas variables en `group_vars`,
`host_vars`, `vars_files` o `--extra-vars`.

`inventory.yml` y `download.local.yml` estan excluidos de Git para evitar
publicar datos internos o credenciales temporales.

## Estructura

```text
.
├── defaults/main.yml
├── meta/main.yml
├── tasks/
│   ├── main.yml
│   ├── install.yml
│   ├── powercenter_base.yml
│   └── env_profile.yml
├── templates/oracle_client_install.rsp.j2
├── ARCHITECTURE.md
└── README.md
```

## Componentes

El role expone dos componentes independientes:

| Variable | Default | Descripcion |
| --- | --- | --- |
| `oracle_client_install` | `true` | Instala Oracle Client 19c. |
| `oracle_client_powercenter_base` | `true` | Configura la base para PowerCenter. |

## Variables principales

Todas tienen valores por defecto en `defaults/main.yml`.

| Variable | Default | Descripcion |
| --- | --- | --- |
| `oracle_user` | `oracle` | Usuario propietario de Oracle. |
| `oracle_group` | `oinstall` | Grupo primario. |
| `oracle_extra_group` | `dba` | Grupo adicional. |
| `oracle_base` | `/u01/home/app/Oracle` | `ORACLE_BASE`. |
| `oracle_client_version` | `19.3.0` | Version instalada. |
| `oracle_home` | `{{ oracle_base }}/product/{{ oracle_client_version }}/dbhome_1` | `ORACLE_HOME` derivado de `oracle_base`. |
| `oracle_inventory` | `/u01/app/oraInventory` | Inventario de Oracle. |
| `oracle_client_stage` | `/tmp/oracle-client-19c` | Directorio temporal de instalacion. |
| `pwc_user` | `infapwc` | Usuario de PowerCenter. |
| `pwc_home` | `/u01/home/app/powercen/Informatica` | Base de PowerCenter. |
| `pwc_binarios` | `{{ pwc_home }}/Binarios/{{ pwc_version }}` | Directorio del instalador. |
| `pwc_version` | `10.5.8` | Version de PowerCenter. |

## Variables obligatorias

Estas variables contienen datos sensibles y deben definirse fuera del role, por
ejemplo en `download.local.yml`, `group_vars`, `host_vars` o con `--extra-vars`:

| Variable | Descripcion |
| --- | --- |
| `oci_installer_url` | URL preautenticada de `LINUX.X64_193000_client.zip`. |
| `pwc_download_user` | Usuario de descarga de Informatica. |
| `pwc_download_password` | Clave de descarga de Informatica. |

Los archivos `download.example.yml` e `inventory.example.yml` quedan en la raiz
como referencia para preparar el entorno local o el repositorio consumidor.

## Validacion

Desde el repositorio consumidor:

```bash
ansible-playbook --syntax-check playbook.yml
```

## Uso

Desde el repositorio consumidor, ubica este role en `roles/oracle_client` y crea
un playbook:

```yaml
# playbook.yml
- hosts: all
  become: true
  vars_files:
    - download.local.yml
  roles:
    - role: oracle_client
      vars:
        oracle_client_install: true
        oracle_client_powercenter_base: false
```

Solo base de PowerCenter:

```yaml
- hosts: all
  become: true
  vars_files:
    - download.local.yml
  roles:
    - role: oracle_client
      vars:
        oracle_client_install: false
        oracle_client_powercenter_base: true
```

Ambos componentes (defaults del role):

```yaml
- hosts: all
  become: true
  vars_files:
    - download.local.yml
  roles:
    - oracle_client
```

Tambien se puede limitar la ejecucion con tags:

```bash
ansible-playbook playbook.yml --tags oracle_client
ansible-playbook playbook.yml --tags powercenter
```

## Variables de entorno

El bloque de variables de entorno se genera desde `oracle_env` y se escribe una
sola vez por usuario mediante `tasks/env_profile.yml`. Para PowerCenter se usa
`pwc_env`, que agrega `LANG` y `LC_ALL` a `oracle_env`.

## Consideraciones

- No publiques una URL preautenticada ni credenciales en el repositorio.
- Oracle Client 19.3 requiere las bibliotecas de compatibilidad disponibles en
  Oracle Linux 8.
- En OL8, Ansible puede usar Python 3.9 mientras la tarea de paquetes ejecuta
  `/usr/bin/dnf` directamente, porque los bindings de DNF pertenecen al Python
  del sistema.
- El usuario `pwc_user` debe existir antes de ejecutar el componente de
  PowerCenter.
- Revisa los terminos de licencia de Oracle antes de redistribuir el instalador.
- Consulta `ARCHITECTURE.md` para el detalle de componentes, flujo de tareas y
  manejo de variables.
