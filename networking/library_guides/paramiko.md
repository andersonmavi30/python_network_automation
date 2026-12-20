# Paramiko — bilingual use case / caso de uso bilingüe

## English

**Purpose:** Paramiko is a general-purpose SSH library. It is useful when a network or Linux-based platform needs raw SSH execution and no higher-level network driver is available.

**Use case:** Execute a platform-specific CLI command while retaining separate stdout and stderr streams.

~~~python
import os
import paramiko

client = paramiko.SSHClient()
client.load_system_host_keys()
client.set_missing_host_key_policy(paramiko.RejectPolicy())

client.connect(
    hostname=os.environ["NETWORK_DEVICE"],
    username=os.environ["NETWORK_USER"],
    password=os.environ["NETWORK_PASSWORD"],
    look_for_keys=False,
    allow_agent=False,
)

try:
    _, stdout, stderr = client.exec_command("show ip interface description")
    print(stdout.read().decode())
    error = stderr.read().decode()
    if error:
        print(error)
finally:
    client.close()
~~~

exec_command() opens a channel for one command. RejectPolicy() avoids silently trusting an unknown host key; register the device key in known_hosts first.

## Español

**Propósito:** Paramiko es una librería SSH de propósito general. Es útil cuando una plataforma de red o Linux necesita ejecución SSH directa y no existe un driver de más alto nivel.

**Caso de uso:** Ejecutar un comando específico conservando por separado stdout y stderr.

exec_command() abre un canal para un comando. RejectPolicy() evita confiar silenciosamente en una clave desconocida; registra la clave del dispositivo en known_hosts antes de usarlo.
