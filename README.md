# Proyecto Base de Automatización

Este proyecto es un **framework de automatización móvil y web** basado en WebdriverIO, Appium 2, Cucumber y TypeScript.  
Su objetivo es ayudar a la comunidad de automatizadores a crear cualquier suite de pruebas desde una **base sólida y escalable**, lista para ejecutar pruebas locales o en la nube (BrowserStack).

⭐ **Si este proyecto te resulta útil, ¡dale una estrella en GitHub!** ⭐

---

## Tabla de Contenidos

- [Pre-requisitos](#pre-requisitos)
  - [Requisitos móviles](#requisitos-móviles)
    - [Instalar Appium y Android Studio](#instalar-appium-y-android-studio)
    - [Configurar variables de entorno](#configurar-variables-de-entorno)
    - [Crear un dispositivo virtual](#crear-un-dispositivo-virtual)
- [Primer Ejecución](#primer-ejecución)
- [Estructura de carpetas](#estructura-de-carpetas)
- [Scripts de npm](#scripts-de-npm)
- [BrowserStack](#browserstack)
- [Contribuciones](#contribuciones)
- [Changelog](#changelog)
- [Contacto](#contacto)

---

## Pre-requisitos

1. Instalar [Git](https://git-scm.com/downloads) y clonar el proyecto.
2. Instalar la última versión de [Node.js](https://nodejs.org/) o usando [nvm](https://github.com/nvm-sh/nvm).
3. Instalar JDK 1.8 o superior: [Java SE Development Kit](https://www.oracle.com/java/technologies/javase-jdk8-downloads.html).

---

## Requisitos móviles

### Instalar Appium y Android Studio

- Instalar [Android Studio](https://developer.android.com/studio)  
- Instalar [Appium 2](https://appium.io/docs/en/about-appium/intro/)  

### Configurar variables de entorno

```text
ANDROID_HOME = C:\Users\TU_USUARIO\AppData\Local\Android\Sdk
JAVA_HOME    = C:\Program Files\Java\jdk1.8.x_xx
Path         += %ANDROID_HOME%\platform-tools
Path         += %ANDROID_HOME%\emulator


