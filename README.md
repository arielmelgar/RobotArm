#   RobotArm & Gripper con sensores de posicion angular 

 ## Descripción
Este repositorio contiene el desarrollo de un brazo robótico articulado controlado mediante un ESP32 y servomotores.  
El sistema permite controlar y monitorear la posición angular de cada articulación mediante potenciómetros acoplados coaxialmente, proporcionando retroalimentación de posición en tiempo real.

Proyecto desarrollado con fines académicos y experimentales,



##  Objetivo General
Desarrollar un brazo robótico mejorado que integre potenciómetros como sensores angulares, emplee un microcontrolador ESP32 y cuente con un sistema de control modular capaz de registrar posiciones detectadas en una tarjeta SD para su análisis.

##  Objetivos Especificos
•	Diseñar una nueva versión del brazo robótico, incorporando mejoras estructurales y funcionales.
•	Sustituir el microcontrolador ESP8266 por un ESP32, aprovechando la cantidad de pines analógicos, mejor procesamiento y conectividad.
•	Adaptar y modificar el código existente para el nuevo microcontrolador, organizándolo en módulos y clases de acuerdo con las practicas aprendidas en la materia.
•	Implementar librerías propias mediante archivos .h para facilitar la revisión y corrección del código al hacer pruebas.
•	Registrar las posiciones angulares detectadas por los potenciómetros y almacenarlas en una tarjeta SD para su análisis posterior.



##  Características
- Microcontrolador ESP32
- Control PWM de servomotores
- Lectura ADC de 12 bits
- Librerías propias reutilizables
- Diseño modular y escalable



##  Hardware Requerido
- ESP32
- Servomotores
- Potenciómetros lineales
- Fuente de alimentación externa para servos
- Estructura mecánica del brazo robótico
- Cables y conectores



##  Software Requerido
- Arduino IDE
- Core ESP32 para Arduino
- Librería Servo



##  Instalación

### 1️. Clonar el repositorio
```bash
git clone https://github.com/arielmelgar/RobotArm/edit/main/README.md
````



### 2️. Instalar Arduino IDE

Descargar e instalar **Arduino IDE** desde el sitio oficial de Arduino.

   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json](https://arduino-ide.softonic.com/?psafe_param=1&utm_source=SEM&utm_medium=paid&utm_campaign=ES_LATAM_DSA_HKD_HUF&gad_source=1&gad_campaignid=20922656616&gbraid=0AAAAAC5PVT5H6t7qf6d1hG9KUf9Ke39b9&gclid=EAIaIQobChMIu4yByOLJkQMVrSZECB1AMgneEAAYASAAEgKglfD_BwE#google_vignette
   ```

### 3️. Instalar el core del ESP32

1. Abrir Arduino IDE.
2. Ir a **Archivo → Preferencias**.
3. En **Gestor de URLs Adicionales de Tarjetas**, agregar:

   ```
   https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json
   ```
4. Presionar **OK**.
5. Ir a **Herramientas → Placa → Gestor de tarjetas**.
6. Buscar **ESP32 by Espressif Systems**.
7. Instalar la última versión.

---

### 4️. Seleccionar la placa

1. Ir a **Herramientas → Placa**.
2. Seleccionar el modelo correspondiente (por ejemplo, *ESP32 Dev Module*).
3. Seleccionar el puerto COM correcto.

---

### 5️. Instalar librerías necesarias

1. Ir a **Programa → Incluir librería → Administrar bibliotecas**.
2. Buscar e instalar:

   * **Servo**

Las librerías propias del proyecto (`ServoJoint`, `ServoAngleSensor`) ya se encuentran incluidas en el repositorio.



### 6️. Cargar el programa

1. Abrir el archivo `main.ino`.
2. Verificar el código.
3. Cargar el programa en el ESP32.



### 7️. Conexión del hardware

Conectar los servomotores y potenciómetros según el esquema eléctrico del proyecto y alimentar el sistema con una fuente externa adecuada.



## Uso

1. Energizar el sistema.
2. Ejecutar el programa cargado en el ESP32.
3. Controlar las articulaciones del brazo robótico.
4. Visualizar la lectura de ángulos en tiempo real.


## Estado del Proyecto

En desarrollo



##  Posibles Mejoras

* Implementación de cinemática inversa
* Control inalámbrico
* Interfaz gráfica de control
* Integración de sensores adicionales



## Autores

-**Amir Luna Padilla**
-**Melissa Velasco Ocampo**
-**Ariel Melgar Cholima**
