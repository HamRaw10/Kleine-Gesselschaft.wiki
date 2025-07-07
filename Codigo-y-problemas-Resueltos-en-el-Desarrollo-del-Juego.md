# Codigo y problemas Resueltos en el Desarrollo del Juego

Este documento detalla algunos de los principales problemas que fuimos resolviendo durante el desarrollo del juego, incluyendo recursos utilizados, videos, links y fragmentos de código relevantes.

---

## Creación del Proyecto

Para iniciar el desarrollo, investigamos qué plugins eran necesarios en Android Studio y cómo generar un proyecto funcional con LibGDX. Utilizamos la herramienta **gdx-liftoff** para crear una base sólida del proyecto.

Este proceso nos permitió entender cómo se estructura un proyecto LibGDX y cómo se integran sus módulos (core, desktop, android, etc.).

 Video que seguimos para crear el proyecto:  
[Cómo crear un proyecto con gdx-liftoff - YouTube](https://youtu.be/6er--FWS0fE?si=ZGP7osBa3xKm-EL_)

---

## Manejo de Inputs

Para manejar los controles del personaje comenzamos con un ejemplo simple, donde se movía un círculo en pantalla. Esto sirvió como base para luego aplicar movimiento a nuestro personaje.

Documentación utilizada:  
[HappyCoding.io - LibGDX Input Tutorial](https://happycoding.io/tutorials/libgdx/input)

 Uno de los desafíos fue evitar que el personaje se salga de los límites de la pantalla. Esto lo resolvimos con una función matemática utilizando `MathUtils.clamp()` de LibGDX, tomando en cuenta el tamaño del personaje y las dimensiones de la pantalla.

###  Código:

```java
public void limitesDelPersonaje(){
    float minX = texture.getWidth() / 2f;
    float maxX = Gdx.graphics.getWidth() - minX;
    float minY = texture.getHeight() / 2f;
    float maxY = Gdx.graphics.getHeight() - minY;
    personajeX = MathUtils.clamp(personajeX, minX, maxX);
    personajeY = MathUtils.clamp(personajeY, minY, maxY);
}
```

---

## Animaciones

Implementamos animaciones básicas para que el personaje dé la impresión de caminar al moverse. Aunque en el futuro vamos a sumar animaciones para minijuegos y más acciones, ya integramos las primeras en la clase `Jugador.java`.

 Código en GitHub:  
[`Jugador.java`](https://github.com/HamRaw10/Kleine-Gesselschaft/blob/4f8b3090b7a9f1da05b719e4bf9b85730675d66a/core/src/main/java/Entidades/Jugador.java)

 Video que seguimos para las animaciones:  
[LibGDX Character Animation - YouTube](https://youtu.be/MNPuGion4Gk?si=Aze1p_6P0emW6B8U)

Video propio explicando y demostrando:


https://github.com/user-attachments/assets/40b880b0-1fe6-4cf0-aba1-7137ec68d5f6

