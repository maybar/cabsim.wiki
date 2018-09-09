# Diseño y desarrollo de una cabina casera para el Flight Simulator 2004. #

## Introducción ##
El proyecto consiste en el diseño y fabricación de una cabina casera, usada en simulación.
El diseño se dirigirá a simular la cabina de un avión ligero, en particular el Cessna 182S, con equipamiento para vuelos VFR e IFR.
Usa como motor de simulación el programa "Microsoft Flight Simulator 2004" el cual ha sido elegido por sus bajas exigencias de recursos del ordenador en el que será instalado.

El diseño también está orientado para el uso en aviación virtual, por lo que será equipado con los programas necesarios para su conexión a redes de voz y datos, de aviación virtual y en particular con los programas base de la aerolínea virtual "AirHispania".


## Características ##
  * Simulación del Cessna 182S. Nota: Otros aviones pueden ser soportados(Cessna 172, Beechcraft B58, Piper Archer, etc).
  * Multi-monitor.
  * Uso de tarjeta ioCard Master para controlar los interruptores y luces del panel de intrumentos.
  * Mueble de madera para el panel .

## Elementos del sistema ##
Las partes del sistema son:
* Ordenador con Motor de simulación basado en Microsoft Flight Simulator FS2004
  * Contiene herramientas de simulación: Edición de escenarios, IVAO, AirHispania, etc
  * Escenarios de España instalados.
* ioCard Master  Placa iocard para manejar entradas y salidas
* Televisor de 32 pulgadas usado para el escenario exterior.
* Asiento ajustable con apoyo para mouse   Yoystick
* Panel con estructura de madera.

El panel contiene:
- Un monitor para Instrumentos generales.
- Un mini monitor para GPS
- Interruptores de luces, baria, alternador, etc.
- palanca de freno de mano y switch para trenes de aterrizaje.
- Luces indicadora OMI, luces de alarma con boton de test.
- Luces de posición de trenes
- Saitek Trim Wheel
- Saitek pro flight Yoke System (mandos    cuadrante de gases)
- Saitek Pro Multi panel
- Saitek pro Panel de radio
- Sitek Pro Flight Rudder pedals
- Saitek keyboard controller

Dimensiones: (85 cm ancho x 115cm alto x 90cm largo) 
Con el asiento incluido: 190 cm de largo


### NOTA: Desarrollos futuros (Cabsim 2.0)
  * Bus de comunicación propietario.
  * Instrumentos analógicos basados en servos.
  * FSCOM  Aplicación para leer y escribir  variables usando FSUIPC, y comunicarlas mediante USB con la placa BusCard.
  * BusCard  Placa electrónica cuya funcionalidad es la comunicar la cabina casera con el PC y controlar el panel de instrumentos usando la ioCard Master y un bus RS485 para instrumentos inteligentes como el COMM.

Foto:
https://lh6.googleusercontent.com/-1WPPOavGaf8/T01sy5hJY0I/AAAAAAAAAhA/S1IbSbTpfAA/s800/DSC00225.JPG