# Instalación
Para tener acceso al nuevo sistema de Input de Unity es necesario activar el paquete, para ello vamos a Assets, Package Manager. En esta ventana tendremos que instalar el paquete Input System.

Puedes seguir paso a paso la instalación en [documentación oficial](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.0/manual/Installation.html).

# Configuración para Mandos

[Guía oficial](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.0/manual/QuickStartGuide.html)

# Acceso a sensores
El acceso a los [sensores](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.0/manual/Sensors.html) por defecto está bloqueado es necesario activar el acceso al sensor que consideremos.


## Giroscopio

Para activar el giroscopio es necesario en el Awake ejecutar la siguiente línea:
`InputSystem.EnableDevice(UnityEngine.InputSystem.Gyroscope.current);`

Para obtener la información relacionada con el movimiento del dispositivo se obtiene utilizando:
`Vector2 move = UnityEngine.InputSystem.Gyroscope.current.angularVelocity.ReadValue();`

El `ReadValue` se puede utilizar directamente en el Update, sin necesidad de utilizar la ventana de configuración del Input System.