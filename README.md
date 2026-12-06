# MathDefenders: Torre de Cálculo

Proyecto grupal del módulo **Paradigmas de Programación** (Institución Universitaria Politécnico Grancolombiano — Facultad de Ingeniería, Diseño e Innovación).

- **Tutor:** David Seligmann
- **Tecnologías:** Java (compilación con `--release 17`, verificado en JDK 26.0.1), JavaFX `21.0.6`, Apache Maven (`3.9.16` + Maven Wrapper), JUnit Jupiter `5.14.4` y Javadoc.
- **Arquitectura:** Programación Orientada a Objetos (POO) con patrón **Modelo–Vista–Controlador (MVC)**. El paquete `com.mathdefenders.modelo` está completamente desacoplado de JavaFX.

---

## Repositorio del proyecto

El código fuente completo y su historial de cambios están disponibles en GitHub:

- **Enlace:** [https://github.com/dabedoyav/paradigmas-programacion-MathDefenders](https://github.com/dabedoyav/paradigmas-programacion-MathDefenders)

Para obtener una copia del repositorio:

```bash
git clone https://github.com/dabedoyav/paradigmas-programacion-MathDefenders.git
```

---

## Cómo ejecutar el juego en Windows

### Prerrequisitos

1. **Java JDK 17 o superior.** Si no lo tienes, descarga el instalador `.msi` de [Eclipse Temurin](https://adoptium.net/es/temurin/releases/) (versión 17, 21 o más reciente). Durante la instalación activa las opciones **"Set JAVA_HOME variable"** y **"Add to PATH"**.
2. **Conexión a internet la primera vez.** El Maven Wrapper descarga automáticamente Maven, JavaFX y las demás dependencias. **No hace falta instalar Maven ni JavaFX por separado.**
3. **Git (opcional).** Solo si vas a clonar el repositorio. También puedes descargarlo como ZIP desde GitHub (**Code → Download ZIP**) y descomprimirlo.

Para verificar que Java quedó bien instalado, abre una terminal nueva y ejecuta:

```powershell
java -version
echo $env:JAVA_HOME
```

El primer comando debe mostrar la versión 17 o superior, y el segundo la carpeta donde quedó instalado el JDK. Si `JAVA_HOME` sale vacío, configúralo en **Configuración → Sistema → Información → Configuración avanzada del sistema → Variables de entorno** y abre una terminal nueva.

### Ejecutar

Abre **PowerShell** en la carpeta del proyecto (donde está el archivo `pom.xml`) y ejecuta:

```powershell
.\mvnw.cmd clean javafx:run
```

Si usas el **Símbolo del sistema (CMD)**, el comando es:

```bat
mvnw.cmd clean javafx:run
```

La primera ejecución tarda un poco mientras se descargan las dependencias. Al terminar se abre la ventana del juego con el menú principal. Para cerrar el juego basta con cerrar la ventana.

### Problemas frecuentes

| Mensaje o síntoma | Solución |
|---|---|
| `'java' no se reconoce como un comando...` | Java no está instalado o no está en el `PATH`. Reinstala Temurin marcando **"Add to PATH"** y abre una terminal nueva. |
| `JAVA_HOME not found` o `JAVA_HOME is set to an invalid directory` | Configura la variable `JAVA_HOME` apuntando a la carpeta del JDK (por ejemplo `C:\Program Files\Eclipse Adoptium\jdk-21...`) y abre una terminal nueva. |
| `release version 17 not supported` | Tienes una versión de Java anterior a la 17. Instala el JDK 17 o superior. |
| `'.\mvnw.cmd' no se reconoce...` o `there is no POM in this directory` | No estás en la carpeta del proyecto. Muévete con `cd` a la carpeta que contiene `pom.xml` y vuelve a intentarlo. |
| Falla la descarga de dependencias | Revisa la conexión a internet (o la red/proxy de la universidad) y vuelve a ejecutar el comando. |

> En macOS o Linux el comando equivalente es `./mvnw clean javafx:run` (si aparece "permission denied", ejecuta antes `chmod +x mvnw`).

---

## Manual del juego

### Descripción

**MathDefenders: Torre de Cálculo** es un juego arcade educativo de cálculo mental. El jugador defiende una torre científica resolviendo operaciones aritméticas contra el reloj, para fortalecer la agilidad mental y el dominio de la jerarquía de operaciones (paréntesis, multiplicación y división, suma y resta).

| Atributo | Especificación |
|---|---|
| Nombre oficial | MathDefenders: Torre de Cálculo |
| Tipo de juego | Arcade educativo de cálculo aritmético y lógica matemática por rondas |
| Jugadores | 1 jugador (modalidad individual local, con tabla de puntajes) |
| Público objetivo | Estudiantes de primaria y secundaria, y adultos que quieran entrenar cálculo mental |
| Lenguaje y tecnologías | Java 17 o superior y JavaFX 21 |
| Arquitectura | Programación Orientada a Objetos con patrón Modelo–Vista–Controlador |

### Objetivo

Superar las **10 rondas** de un nivel sin quedarte sin vidas. Cada ronda muestra una operación y cuatro posibles resultados; solo uno es correcto. Al ganar un nivel se desbloquea el siguiente.

### Cómo se juega, paso a paso

1. **Menú principal.** Escribe tu nombre en el campo *Nombre del Jugador* y elige un nivel. Los niveles aún bloqueados aparecen deshabilitados. Si dejas el nombre vacío, el juego te lo indica y no inicia.
2. **Iniciar partida.** Pulsa **INICIAR PARTIDA**. Empiezas con **3 vidas** y el reloj de la primera ronda arranca de inmediato.
3. **Cada ronda.** En el panel de resolución aparece una operación y cuatro botones (**A, B, C y D**) con resultados posibles: una respuesta correcta y tres distractores cercanos. Elígela antes de que se agote el tiempo. Las opciones cambian de lugar en cada ronda.
4. **Respuesta.** El juego te muestra al instante si acertaste (*¡Escudo activado!* con los puntos ganados) o fallaste (*¡Impacto en la torre!*, junto con la respuesta correcta). Si se acaba el tiempo, cuenta como error y también se muestra la respuesta correcta. Tras un breve instante, pasa solo a la siguiente ronda.
5. **Fin de la partida.** Termina al completar las 10 rondas o cuando la torre se queda sin vidas. Aparece el **resumen** con tus estadísticas.
6. **Después del resumen.** Puedes pasar al **siguiente nivel** (si ganaste), **reintentar** el nivel (si perdiste), volver al menú o ver la tabla de puntajes.

### Reglas

| Regla | Detalle |
|---|---|
| Rondas | Cada partida tiene exactamente **10 rondas**. |
| Vidas | La torre empieza con **3 vidas**. Un error o quedarse sin tiempo resta **1 vida** y reinicia la racha. |
| Puntos por acierto | Los puntos base del nivel: **100** (Nivel 1), **150** (Nivel 2) o **200** (Nivel 3). La rapidez no cambia el puntaje. |
| Bono por racha | A partir de **3 aciertos seguidos**, cada acierto suma **+50 puntos** extra. Un error reinicia la racha. |
| Victoria | Completar las 10 rondas con al menos 1 vida. Desbloquea el siguiente nivel. |
| Derrota | Llegar a 0 vidas termina la partida de inmediato, incluso si era la ronda 10. |
| Desbloqueo | Solo el **Nivel 1** está disponible al inicio. Cada nivel se desbloquea al ganar el anterior. |

### Niveles

| Nivel | Operaciones | Números | Puntos por acierto | Tiempo por ronda | Ejemplos |
|---|---|---|---|---|---|
| **1 — Básico** | Sumas y restas | 1 a 50 | 100 (+50 por racha) | 30 s | `38 + 15 - 12 = 41` · `50 - 12 = 38` |
| **2 — Intermedio** | Multiplicación, división exacta y combinadas con multiplicación | 2 a 20 | 150 (+50 por racha) | 25 s | `84 ÷ 7 = 12` · `(14 × 3) - 12 = 30` |
| **3 — Avanzado** | Jerarquía de operaciones, con y sin paréntesis | 2 a 30 | 200 (+50 por racha) | 20 s | `18 ÷ 3 + 7 × 4 = 34` · `(5 + 3) × (9 - 4) = 40` |

Todos los resultados son números enteros no negativos, y las divisiones siempre son exactas.

**Recuerda el orden de las operaciones:** primero lo que está entre paréntesis, luego multiplicaciones y divisiones de izquierda a derecha, y al final sumas y restas. Por eso `18 ÷ 3 + 7 × 4` se resuelve como `6 + 28`.

### Controles

| Acción | Mouse | Teclado |
|---|---|---|
| Elegir la opción A | Clic en el botón **A** | **A** o **1** |
| Elegir la opción B | Clic en el botón **B** | **B** o **2** |
| Elegir la opción C | Clic en el botón **C** | **C** o **3** |
| Elegir la opción D | Clic en el botón **D** | **D** o **4** |
| Salir de la partida | Botón **Menú** (arriba a la derecha) | — |

También funcionan las teclas numéricas del teclado numérico (1 a 4).

### Pantallas del juego

**Menú principal.** Nombre del jugador, selección de nivel y cuatro botones:
- **INICIAR PARTIDA**: comienza una partida en el nivel elegido.
- **CÓMO JUGAR / REGLAS**: muestra un resumen de las reglas.
- **TABLA DE PUNTAJES**: abre el ranking.
- **SALIR DEL JUEGO**: cierra la aplicación.

**Partida en curso.**
- *Barra superior:* vidas (corazones), ronda actual, racha, puntos y botón **Menú**.
- *Panel izquierdo:* la torre y la barra de **energía del escudo**, que baja con el tiempo de la ronda. Cambia de color al quedar poco tiempo y muestra el porcentaje y los segundos restantes.
- *Panel derecho:* la operación actual y los cuatro botones de respuesta.

**Resumen de la partida.** Indica si la torre fue defendida (*¡MISIÓN CUMPLIDA!*) o destruida (*MISIÓN FALLIDA*), y muestra:
- Puntaje total obtenido.
- Operaciones resueltas correctamente, con el porcentaje de precisión.
- Mejor racha consecutiva.
- Vidas restantes al finalizar.
- Estado de desbloqueo de niveles.

**Tabla de puntajes.** Lista las partidas terminadas con las columnas *Jugador, Nivel, Puntaje, Precisión* y *Fecha*. Se puede filtrar por nivel y ordenar por **mayor puntaje** (opción inicial), **mayor precisión**, **más recientes** o **alfabético por nombre**.

### Datos que debes saber

- **Perfil por nombre.** El nombre identifica al jugador sin distinguir mayúsculas: *Ana* y *ana* son el mismo perfil, con sus propios niveles desbloqueados y puntajes.
- **Abandonar una partida.** Si pulsas **Menú** durante una partida, esta no se registra en la tabla de puntajes. Solo se registran las partidas que llegan al resumen, ya sea con victoria o con derrota.
- **Datos en memoria.** El ranking y los niveles desbloqueados se guardan solo mientras el juego está abierto. Al cerrarlo, todo se reinicia.

---

## Estructura del proyecto

```text
C:\paradigmas de programacion
├── pom.xml
├── mvnw / mvnw.cmd
├── .mvn/wrapper/
├── MathDefenders.jar            # JAR ejecutable (Windows, Java 17 o superior)
├── docs/
│   └── apidocs/                 # Documentación HTML Javadoc generada (index.html)
└── src/
    ├── main/resources/com/mathdefenders/vista/
    │   └── estilos.css              # Estilos visuales de la interfaz
    ├── main/java/com/mathdefenders/controlador/
    │   ├── package-info.java
    │   └── ControladorJuego.java    # Controlador MVC: conecta vistas y modelo
    ├── main/java/com/mathdefenders/vista/
    │   ├── package-info.java
    │   ├── Lanzador.java            # Clase principal del JAR y punto de entrada desde un IDE
    │   ├── MathDefendersApp.java    # Aplicación JavaFX principal
    │   ├── VistaMenu.java
    │   ├── VistaPartida.java
    │   ├── VistaRanking.java
    │   └── VistaResumen.java
    ├── main/java/com/mathdefenders/modelo/
    │   ├── package-info.java
    │   ├── EstadoPartida.java
    │   ├── FabricaGeneradores.java
    │   ├── GeneradorNivel.java
    │   ├── GestorPuntajes.java
    │   ├── Jugador.java
    │   ├── NivelAvanzado.java
    │   ├── NivelBasico.java
    │   ├── NivelDificultad.java
    │   ├── NivelIntermedio.java
    │   ├── Partida.java
    │   ├── RegistroPuntaje.java
    │   ├── ResultadoRonda.java
    │   ├── ResumenPartida.java
    │   ├── RetoMatematico.java
    │   └── Torre.java
    └── test/java/com/mathdefenders/modelo/
        ├── GeneradoresNivelTest.java
        ├── GestorPuntajesTest.java
        ├── NivelDificultadYJugadorTest.java
        ├── PartidaTest.java
        ├── RegistroPuntajeTest.java
        ├── ResultadoRondaYResumenPartidaTest.java
        ├── RetoMatematicoTest.java
        └── TorreTest.java
```

---

## Comandos de compilación, pruebas y Javadoc

Si tienes Maven instalado en tu equipo puedes usar `mvn`; si no lo tienes instalado, usa el **Maven Wrapper** incluido en el repositorio (`.\mvnw.cmd` en Windows PowerShell o `./mvnw` en Linux/macOS):

### Con Maven Wrapper (recomendado para todo el equipo)
```powershell
# Compilar y ejecutar todas las pruebas unitarias JUnit 5
.\mvnw.cmd clean test

# Generar la documentación HTML de Javadoc en docs/apidocs/index.html
.\mvnw.cmd javadoc:javadoc

# Ejecutar todo en un solo paso
.\mvnw.cmd clean test javadoc:javadoc
```

### Con Maven instalado globalmente
```powershell
mvn clean test
mvn javadoc:javadoc
```

### Ubicación del Javadoc
Al ejecutar `javadoc:javadoc`, la documentación HTML completa (clases, enumeraciones, atributos, constructores y métodos) queda generada en:
- `docs/apidocs/index.html`



