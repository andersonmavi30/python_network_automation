# Netmiko — bilingual use case / caso de uso bilingüe

## English

**Purpose:** Netmiko provides direct SSH/CLI access to network devices. The repository already covers show ip interface brief, show running-config, and configuration backup. This additional example collects interface descriptions.

**Use case:** Verify that operational interface descriptions match the cabling or circuit inventory.

~~~python
import os
from netmiko import ConnectHandler

device = {
    "device_type": "cisco_ios",
    "host": os.environ["NETWORK_DEVICE"],
    "username": os.environ["NETWORK_USER"],
    "password": os.environ["NETWORK_PASSWORD"],
}

with ConnectHandler(**device) as connection:
    output = connection.send_command("show interfaces description")
    print(output)
~~~

send_command() executes a read-only CLI command. Credentials are read from environment variables instead of being committed.

## Español

**Propósito:** Netmiko ofrece acceso SSH/CLI directo a dispositivos de red. El repositorio ya cubre show ip interface brief, show running-config y el backup. Este ejemplo adicional recopila las descripciones de las interfaces.

**Caso de uso:** Verificar que la descripción operativa de cada interfaz coincida con el cableado o inventario del circuito.

El bloque usa send_command() para una consulta de solo lectura y variables de entorno para no guardar credenciales en Git.
