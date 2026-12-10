# **Manual del Usuario — Juego de Naves**

**Proyecto:** Juego de Naves en Consola (Actividad 8)

**Institución:** E.E.S.T. N.º 1 «Eduardo Ader» — Vicente López

**Asignatura:** Laboratorio de Programación (LPR) — 5° Año

**Autor:** Maier, Alexis

**Versión:** v1.0.0 | **Fecha:** 30/11/2026

## **Control de versiones**

| Versión | Fecha | Descripción |
| **v1.0.0** | 30/11/2026 | Emisión de la guía inicial del usuario para la versión ejecutable en consola. |

## **1. Requisitos mínimos del sistema**

- **Sistema Operativo:** Windows 10 o Windows 11 (64-bit). (El juego usa `<windows.h>` y `<conio.h>`).
- **Consola:** Windows PowerShell o Símbolo del sistema (CMD).
- **Compilador (si compila):** g++ (MinGW-w64).
- **Espacio en disco:** 10 MB disponibles.

## **2. Guía paso a paso de ejecución**

### **Paso 1: Apertura de la terminal**
Abra la carpeta del proyecto `juego-de-naves` y abra PowerShell en esa ubicación.

### **Paso 2: Compilación (si es necesario)**
`g++ src/main.cpp -o src/juegodenaves.exe`

### **Paso 3: Invocación del ejecutable**
`.\src\juegodenaves.exe`

### **Paso 4: Inicio**
Escriba su nombre y apellido y presione Enter. El nombre se mostrará en el HUD durante la partida.

## **3. Controles y pantalla de juego**

- **W / S:** mover la nave hacia arriba / abajo.
- **A / D:** mover la nave hacia la izquierda / derecha.
- **ESPACIO:** disparar.
- **HUD:** muestra PILOTO, VIDAS (3 iniciales) y PUNTAJE (+10 por asteroide destruido).

## **4. Fin del juego**
Al perder las 3 vidas aparece "GAME OVER" junto con el puntaje final. Presione cualquier tecla para cerrar.

## **5. Resolución de problemas frecuentes (FAQ)**

### **1. No compila en Linux/macOS.**
- **Causa:** El programa usa APIs de Windows (`windows.h`, `conio.h`).
- **Solución:** Compilar y ejecutar en Windows con MinGW-w64.

### **2. La ventana se cierra al instante.**
- **Causa:** Se ejecutó con doble clic.
- **Solución:** Ejecute desde PowerShell con `.\src\juegodenaves.exe`.

### **3. "g++ no se reconoce como un comando".**
- **Causa:** MinGW no está en el PATH.
- **Solución:** Instale MSYS2/MinGW y agregue `bin` al PATH.

## **6. Referencias**
- Stroustrup, B. (2013). The C++ programming language (4th ed.). Addison-Wesley.
- Maier, A. (2026). Actividad 8: Juego de naves en consola (v3.0.0) [Código fuente]. GitHub. https://github.com/alitomaier2010-netizen/juego-de-naves
- Maier, A. (2026). Actividad 8: Juego de naves en consola (v3.0.0) [Código fuente]. GitLab. https://gitlab.com/Alitopro/juego-de-naves
