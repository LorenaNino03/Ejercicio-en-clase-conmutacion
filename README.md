# Ejercicio-en-clase-conmutacion

Ejercicio en Clase
Desarrollar un sistema de gestión y análisis en tiempo real para redes convergentes (voz, video y datos) con plantillas de configuración par a
switches routers Cisco y Huawei

# Objetivo General
Diseñar e implementar un software (puede ser en Python, java, c o el lenguaje de programación que maneje) a partir de un prompt base que
permita
Generar plantillas de configuración para switches y routers Cisco y Huawei.
Visualizar dashboards de disponibilidad, rendimiento y eventos.
Analizar tráfico de voz y video en tiempo real, incluyendo métricas de QoS.
Gestionar VLAN Voice y tráfico sensible al retardo.
Aplicar ACLs para control de tráfico.

Se desarrolla el siguiente prompt para poder generar el software.

Actúa como un Senior Network Automation Architect y Desarrollador Senior en Python. Mi objetivo es desarrollar un "Sistema de Gestión y Análisis de Redes Convergentes" (NMS) capaz de manejar tráfico de voz, video y datos en entornos multi-vendor (Cisco y Huawei).

### REQUERIMIENTOS TÉCNICOS DEL SISTEMA
1. GENERADOR DE CONFIGURACIONES: Utiliza Jinja2 para crear plantillas dinámicas de configuración para switches y routers Cisco (IOS/XE) y Huawei (VRP). Debe incluir parámetros para interfaces, ruteo básico y seguridad.
2. DASHBOARD DE TIEMPO REAL: Diseña la estructura de un dashboard usando Streamlit o Dash para visualizar disponibilidad (ICMP/SNMP), rendimiento (latencia/jitter) y eventos críticos.
3. ANÁLISIS DE TRÁFICO Y QOS: Implementa una lógica en Python (usando Scapy o PyShark) para capturar y analizar tráfico de voz/video en tiempo real. Debe calcular métricas de QoS como Jitter, Latencia y Packet Loss.
4. GESTIÓN DE SEGURIDAD Y VLAN: El sistema debe permitir la creación de Voice VLANs y la aplicación de ACLs específicas para priorizar el tráfico sensible al retardo (EF para voz, AF41 para video).

### ENTREGABLES ESPERADOS
- Arquitectura modular del proyecto (estructura de carpetas y clases).
- Scripts base en Python utilizando librerías como Netmiko (para despliegue), Jinja2 (para plantillas) y Scapy (para análisis).
- Ejemplos de plantillas YAML para los datos de los dispositivos.
- Lógica de filtrado de tráfico para identificar flujos de voz y video.

### RESTRICCIONES
- El código debe ser escalable y seguir principios SOLID.
- Diferenciar claramente la sintaxis entre Cisco CLI y Huawei VRP.
- Incluir manejo de errores para conexiones fallidas hacia los dispositivos.

Por favor, comienza con el diseño de la arquitectura y el módulo de generación de plantillas.

# Arquitectura: 
<img width="914" height="542" alt="image" src="https://github.com/user-attachments/assets/64665db8-9330-4201-847b-38dfcfa3f2fc" />


# Diferenciación Cisco vs Huawei más crítica
<img width="972" height="573" alt="image" src="https://github.com/user-attachments/assets/626c3266-1a28-4a71-a645-c0f6c86c2294" />

# Paso 1 — Verificar que tienes Python instalado

<img width="373" height="43" alt="image" src="https://github.com/user-attachments/assets/ab083fa7-cc68-4c50-93cb-8233cf56e5f8" />

# Paso 2 — Verificar que tienes pip

<img width="936" height="48" alt="image" src="https://github.com/user-attachments/assets/ac098d77-a005-40aa-b3d9-7a84b9bebcc5" />

# Paso 3 — Ir a la carpeta donde descargaste el proyecto
Se descargan las configuraciones dadas por la IA al enviar el prompt, luego en Python se mueven a las carpetas correctas para así poder verlas y que se ´pueda correr 

<img width="1060" height="1012" alt="image" src="https://github.com/user-attachments/assets/08eea124-9251-4d63-b8da-00d614303290" />

# paso 4- Se corre

<img width="1085" height="485" alt="image" src="https://github.com/user-attachments/assets/224f4637-5a37-4c48-be28-dc0cd7e7dc29" />

# Configuración Cisco:

<img width="1283" height="1012" alt="image" src="https://github.com/user-attachments/assets/2efd01c7-9558-4f16-84b9-b9f3a1f2c0de" />

# Configuración Huawei:

# Paso 1 y 2 — Verificar qué hay en la carpeta huawei- Paso 2 — Crear las plantillas Huawei que faltan

<img width="930" height="835" alt="image" src="https://github.com/user-attachments/assets/e1ca22b5-ecfe-4ee7-8fa4-bdcc9c4e374d" />

# Se corre y se visualizan las dos plantillas.

<img width="1440" height="944" alt="image" src="https://github.com/user-attachments/assets/ca735185-f843-41a3-9724-b2c05ed12c8d" />

<img width="1207" height="1026" alt="image" src="https://github.com/user-attachments/assets/b9325012-bdb8-4a9d-91fd-411e9d8cf2f6" />

#  DEMO: Carga de Inventario YAML

<img width="1218" height="400" alt="image" src="https://github.com/user-attachments/assets/cae3d430-43f1-496e-b9eb-c0ae9edc24f3" />

#   DEMO: Seguridad - Dry Run de Voice VLAN

<img width="1460" height="526" alt="image" src="https://github.com/user-attachments/assets/35248a8a-d17a-4eb8-8a11-9c1be068d87f" />

Fue completado, por lo que se procede a ver el dashboard.

# Dashboard

<img width="938" height="326" alt="image" src="https://github.com/user-attachments/assets/7e845f22-0c2e-4930-ac6c-3adfe6e30c99" />

# Correr el dashboard

<img width="1062" height="641" alt="image" src="https://github.com/user-attachments/assets/09a663d9-a52b-4031-b557-c947ca2e90ff" />

# El dashboard muestra:

KPIs en tiempo real: dispositivos online, latencia, jitter, MOS score de voz
Gráfica de latencia/jitter con el límite ITU-T G.114 para voz
Dona de tráfico QoS con distribución EF/AF41
Tabla de dispositivos Cisco y Huawei con estado por colores
Eventos y alertas críticos
Packet loss por VLAN con umbral del 1% para voz
Auto-refresh configurable desde el sidebar

<img width="1905" height="907" alt="image" src="https://github.com/user-attachments/assets/ebaad6bd-549a-46df-9bcb-6d7d70bb10ed" />

# Estado de dispositivos:

<img width="1371" height="635" alt="image" src="https://github.com/user-attachments/assets/ffc3c780-e8fa-4aca-a296-090c454fe3b3" />

# Perdida de paquetes:

<img width="1373" height="351" alt="image" src="https://github.com/user-attachments/assets/b0e124e0-9e40-4d22-a93c-9f966308aeac" />














