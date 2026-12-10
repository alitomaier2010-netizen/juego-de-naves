# **Manual Técnico del Programador — Juego de Naves**

**Proyecto:** Juego de Naves en Consola (Actividad 8)

**Institución:** E.E.S.T. N.º 1 «Eduardo Ader» — Vicente López

**Asignatura:** Laboratorio de Programación (LPR) — 5° Año

**Docente:** Mansilla Muñoz York Elías

**Autor / Grupo:** Maier, Alexis

**Fecha:** 30/11/2026 | **Versión:** v1.0.0

## **Control de versiones y changelog**

| Versión | Fecha | Autor | Descripción de cambios |
| **v1.0.0** | 30/11/2026 | Alexis Maier | Versión inicial: clases Nave/Asteroide/Bala, HUD y puntaje. |

## **1. Arquitectura del sistema y entorno de desarrollo**

### **Requisitos del entorno**
- **Sistema:** Windows 10/11 (depende de `<windows.h>` y `<conio.h>`).
- **Compilador:** g++ (MinGW-w64).
- **IDE recomendado:** Visual Studio Code con extensión C/C++.

### **Estructura de directorios del repositorio**
- `src/main.cpp` — código fuente (clases y bucle principal).
- `docs/` — informe y manuales.
- `capturas/` — evidencias de ejecución.
- `.github/workflows/mirror-gitlab.yml` — espejo automático a GitLab.

## **2. Diseño orientado a objetos**

- **Nave:** atributos privados `x, y, vidas`. Métodos: `getX()`, `getY()`, `getVidas()`, `reducirVida()`, `pintar()`, `borrar()`, `mover(char tecla)`. Límites: x de 2 a 70, y de 3 a 20.
- **Asteroide:** atributos privados `x, y`. `mover()` lo hace caer y, al pasar la fila 23, lo reubica arriba en columna aleatoria.
- **Bala:** atributos privados `x, y`. `mover()` la sube; `fueraDeRango()` indica si superó el borde superior (y < 4).

### **Encapsulamiento**
Las variables internas son `private`. Desde `main()` no se puede modificar `vidas` directamente; la única forma es `reducirVida()`.

## **3. Bucle principal (main)**

1. Dibuja el HUD (piloto, vidas y puntaje).
2. Si hay tecla (`_kbhit()`), la lee con `_getch()` convertida con `tolower()`: ESPACIO crea una `Bala`; otras teclas mueven la nave.
3. Mueve balas y elimina (con `delete`) las que salen de rango.
4. Mueve asteroides y evalúa colisiones asteroide-nave (resta vida) y bala-asteroide (suma 10 puntos).
5. `Sleep(30)` regula la velocidad. Si `vidas == 0` termina el ciclo.

## **4. Memoria dinámica y puntaje**
Asteroides y balas se crean con `new` y se guardan en `vector<Asteroide*>` y `vector<Bala*>`. Cada reemplazo hace `delete` del objeto anterior y al finalizar se liberan los restantes. El puntaje (`int puntaje = 0`) suma 10 por asteroide destruido y se muestra en el HUD y en Game Over.

## **5. Instrucciones de compilación y depuración**

`g++ src/main.cpp -o src/juegodenaves.exe`
`.\src\juegodenaves.exe`

**Diagnóstico de errores frecuentes:**
- `g++ no se reconoce`: agregar MinGW al PATH.
- Errores de `<windows.h>`/`<conio.h>`: compilar en Windows (no Linux/macOS).

## **6. Referencias**
- Stroustrup, B. (2013). The C++ programming language (4th ed.). Addison-Wesley.
- Maier, A. (2026). Actividad 8: Juego de naves en consola (v3.0.0) [Código fuente]. GitHub. https://github.com/alitomaier2010-netizen/juego-de-naves
- Maier, A. (2026). Actividad 8: Juego de naves en consola (v3.0.0) [Código fuente]. GitLab. https://gitlab.com/Alitopro/juego-de-naves
