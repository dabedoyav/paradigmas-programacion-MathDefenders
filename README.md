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

## Estado del proyecto por entregas

- **Entrega 1 (Semana 3):** Propuesta formal, reglas del juego, niveles, puntuación y mockups aprobados.
- **Entrega 2 (Semana 5 — Lista):** Modelo de negocio completo en `com.mathdefenders.modelo`, pruebas unitarias automatizadas en JUnit 5 (71 pruebas en 8 clases) y documentación HTML generada con Javadoc (incluyendo miembros privados).
- **Entrega 3 (Semanas 7 y 8 — Pendiente):** Interfaz gráfica completa en JavaFX, controladores, diagramas UML actualizados y presentación de sustentación.

---

## Reparto de actividades y clases del modelo (Entrega 2)

| Integrante | Clases y componentes asignados |
|---|---|
| **Diego Bedoya Velásquez** | `NivelDificultad`, `EstadoPartida`, `Jugador` + pruebas unitarias y Javadoc |
| **Diego Buitrago González** | `Torre`, `RetoMatematico` + pruebas unitarias y Javadoc |
| **Javier Buitrago Flórez** | `GeneradorNivel`, `NivelBasico`, `NivelIntermedio`, `NivelAvanzado`, `FabricaGeneradores` + pruebas unitarias y Javadoc |
| **Santiago Borda Gutiérrez** | `Partida`, `ResultadoRonda`, `ResumenPartida` + pruebas unitarias y Javadoc |
| **Yeimmy Bernal Tejedor** | `RegistroPuntaje`, `GestorPuntajes`, pruebas unitarias de ranking , configuración Maven (`pom.xml`, `mvnw`) y generación de Javadoc |

---

## Estructura del proyecto

```text
C:\paradigmas de programacion
├── pom.xml
├── mvnw / mvnw.cmd
├── .mvn/wrapper/
├── docs/
│   └── apidocs/                 # Documentación HTML Javadoc generada (index.html)
└── src/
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

### Ubicación del Javadoc para Entrega 2
Al ejecutar `javadoc:javadoc`, la documentación HTML completa (clases, enumeraciones, atributos, constructores y métodos) queda generada en:
- `docs/apidocs/index.html`



