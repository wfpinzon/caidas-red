# 🌐 Diagnóstico de Conectividad y Caídas de Red Local (LAN/Wi-Fi)

### 1. Síntoma Común
El usuario reporta "Acceso a Internet limitado", incapacidad para abrir aplicativos internos o navegación intermitente, a pesar de tener el cable conectado o señal Wi-Fi.

### 2. Protocolo de Diagnóstico Nivel 2 (Causa Raíz)

#### Paso A: Verificar Direccionamiento IP (DHCP)
Ejecutar en CMD para validar si el equipo recibió una IP válida de la empresa o una IP de autoconfiguración errónea (APIPA: `169.254.X.X`):
```cmd
ipconfig /all
```
*Si la IP es APIPA, el equipo no se está comunicando con el servidor DHCP.*

#### Paso B: Liberar y Renovar Concesión IP
Fuerza la solicitud de una nueva dirección al servidor DHCP:
```cmd
ipconfig /release
ipconfig /renew
```

#### Paso C: Prueba de Resolución de Nombres (DNS)
Comprobar si el servidor DNS corporativo está traduciendo correctamente las direcciones:
```cmd
nslookup mi-servidor-interno.empresa.local
nslookup google.com
```
*Si falla la resolución interna pero responde la externa, el problema está en los servidores DNS locales.*

#### Paso D: Limpieza de Caché DNS y Restablecimiento de Capa de Red
Si los pasos anteriores fallan, limpiar registros corruptos en el sistema:
```cmd
ipconfig /flushdns
netsh int ip reset
netsh winsock reset
```
*Nota: Requiere reiniciar el equipo después de ejecutar estos comandos.*
