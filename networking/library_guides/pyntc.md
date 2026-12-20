# pyNTC — bilingual use case / caso de uso bilingüe

## English

**Purpose:** pyNTC provides lifecycle-oriented methods such as facts, show commands, running configuration, backups, save, and controlled configuration. Cisco examples already include the standard interface, running-config, and backup workflow.

**Use case:** Check OSPF neighbors through the same lifecycle-oriented device object.

~~~python
import os
from pyntc import ntc_device

device = ntc_device(
    host=os.environ["NETWORK_DEVICE"],
    username=os.environ["NETWORK_USER"],
    password=os.environ["NETWORK_PASSWORD"],
    device_type="cisco_ios_ssh",
)

device.open()
try:
    print(device.show("show ip ospf neighbor", raw_text=True))
finally:
    device.close()
~~~

show() executes a read-only command. Keep backup_running_config() for the existing backup workflow and review save() or config() before enabling changes.

## Español

**Propósito:** pyNTC ofrece métodos orientados al ciclo de vida: facts, comandos show, running configuration, backups, save y configuración controlada. Los ejemplos Cisco ya incluyen interfaces, running-config y backup.

**Caso de uso:** Validar los vecinos OSPF usando el mismo objeto orientado al ciclo de vida.

show() ejecuta un comando de solo lectura. Para el backup existente se mantiene backup_running_config(); los métodos save() y config() deben revisarse antes de habilitar cambios.
