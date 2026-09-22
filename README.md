# Oracle Client 19c en Oracle Linux 8

Playbook de Ansible para instalar Oracle Client 19.3.0.0.0 en Oracle Linux 8.
La instalacion utiliza una URL preautenticada para descargar el instalador y
configura Oracle Client bajo `/u01/home/app/Oracle`.

## Requisitos

- Oracle Linux 8.
- Acceso SSH con privilegios `sudo`.
- Python 3.9 instalado en los hosts administrados.
- Ansible instalado en el equipo de control.
- Archivo `LINUX.X64_193000_client.zip` disponible mediante una URL accesible
  desde los hosts administrados.

El playbook crea o configura el usuario `oracle`, los grupos `oinstall` y `dba`,
los directorios requeridos y las variables de entorno. Si Oracle Client o el
instalador ya existen, evita repetir las operaciones correspondientes.

## Preparacion

Crea los archivos locales desde los ejemplos:

```bash
cp inventory.example.yml inventory.yml
cp download.example.yml download.local.yml
```

Edita `inventory.yml` con el hostname, usuario, llave SSH e interprete Python
del entorno.

Edita `download.local.yml` y reemplaza la URL de ejemplo:

```yaml
oci_installer_url: https://url-preautenticada/LINUX.X64_193000_client.zip
```

`inventory.yml` y `download.local.yml` estan excluidos de Git para evitar
publicar datos internos o credenciales temporales.

## Validacion

```bash
ansible-inventory --graph
ansible all -m ping
ansible-playbook --syntax-check playbook_install_oraclient.yml
```

## Instalacion

```bash
ansible-playbook playbook_install_oraclient.yml
```

La instalacion queda en:

```text
ORACLE_BASE=/u01/home/app/Oracle
ORACLE_HOME=/u01/home/app/Oracle/product/19.3.0/dbhome_1
```

## Consideraciones

- No publiques una URL preautenticada en el repositorio.
- Oracle Client 19.3 requiere las bibliotecas de compatibilidad disponibles en
  Oracle Linux 8.
- En OL8, Ansible puede usar Python 3.9 mientras la tarea de paquetes ejecuta
  `/usr/bin/dnf` directamente, porque los bindings de DNF pertenecen al Python
  del sistema.
- Revisa los terminos de licencia de Oracle antes de redistribuir el instalador.
