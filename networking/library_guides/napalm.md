# NAPALM — bilingual use case / caso de uso bilingüe

## English

**Purpose:** NAPALM exposes structured getters and safe configuration workflows across supported drivers. Existing vendor toolkits already collect interfaces, routes, environment data, and running configuration.

**Use case:** Collect structured BGP neighbor state for an operational validation.

~~~python
import os
from napalm import get_network_driver

driver = get_network_driver("ios")
device = driver(
    hostname=os.environ["NETWORK_DEVICE"],
    username=os.environ["NETWORK_USER"],
    password=os.environ["NETWORK_PASSWORD"],
)

device.open()
try:
    bgp = device.get_bgp_neighbors()
    print(bgp)
finally:
    device.close()
~~~

get_bgp_neighbors() returns structured data, easier to validate or export than parsing CLI text. Availability depends on the platform driver.

## Español

**Propósito:** NAPALM expone getters estructurados y flujos seguros mediante drivers compatibles. Los toolkits existentes ya recopilan interfaces, rutas, environment y running configuration.

**Caso de uso:** Obtener el estado estructurado de los vecinos BGP para validar la operación.

get_bgp_neighbors() entrega datos estructurados para validarlos o exportarlos sin analizar texto CLI. La disponibilidad depende del driver.
