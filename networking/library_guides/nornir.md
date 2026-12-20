# Nornir — bilingual use case / caso de uso bilingüe

## English

**Purpose:** Nornir loads inventory and orchestrates tasks across multiple devices. The repository already uses it for facts, interfaces, routes, troubleshooting, and backups.

**Use case:** Run a new operational check on every inventory device and keep the result associated with its hostname.

~~~python
from nornir import InitNornir
from nornir_netmiko.tasks import netmiko_send_command
from nornir_utils.plugins.functions import print_result

nr = InitNornir(config_file="config.yaml")
result = nr.run(
    task=netmiko_send_command,
    command_string="show ip protocols",
    read_timeout=60,
)
print_result(result)
~~~

InitNornir() loads the inventory, nr.run() fans out the task, and print_result() preserves per-host context.

## Español

**Propósito:** Nornir carga el inventario y orquesta tareas en múltiples dispositivos. El repositorio ya lo utiliza para facts, interfaces, rutas, troubleshooting y backups.

**Caso de uso:** Ejecutar una validación operativa nueva en todos los dispositivos del inventario y conservar el resultado asociado a cada hostname.

InitNornir() carga el inventario, nr.run() distribuye la tarea y print_result() conserva el contexto por dispositivo.
