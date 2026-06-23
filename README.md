Signal Control Unit con estética de panel industrial retro-futurista. Lo que hace cada parte:
Panel Wi-Fi (ámbar)
Toggle animado con efecto de pulso
Onda de señal animada que fluye cuando está activo
Lee datos reales de navigator.connection: velocidad, latencia, tipo de red, modo ahorro
Barras de señal basadas en el tipo de conexión efectiva (4g/3g/2g)
Muestra el comando de terminal exacto para activar/desactivar en Windows, macOS y Linux
Panel Bluetooth (cian)
Radar giratorio animado con blips de dispositivos detectados
Botón ⟡ ESCANEAR DISPOSITIVOS usa la Web Bluetooth API real — abre el selector nativo del navegador y registra el dispositivo elegido
Los dispositivos aparecen en el radar como puntos activos
Comandos de terminal para rfkill, blueutil y PowerShell
Limitación del navegador: Los toggles de la UI reflejan estado lógico, pero activar/desactivar la radio de hardware requiere permisos de sistema. Para eso están los comandos de terminal que aparecen debajo de cada switch. El escaneo Bluetooth sí funciona nativamente en Chrome/Edge en Android y desktop.# signal-swich-js-swich
signal-swich-js controlador Bluetooth y wifi
