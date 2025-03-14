# Guía de Instalación de SIR Model Simulation

## Requisitos Previos
Antes de instalar y ejecutar el proyecto, asegúrate de tener los siguientes requisitos previos:

1. **Java Development Kit (JDK) 11 o superior**: Puedes descargarlo desde [Oracle](https://www.oracle.com/java/technologies/javase-jdk11-downloads.html) o [OpenJDK](https://openjdk.java.net/install/).
2. **JavaFX SDK**: Puedes descargarlo desde [OpenJFX](https://openjfx.io/).
3. **Git**: Para clonar el repositorio. Puedes descargarlo desde [Git SCM](https://git-scm.com/).

## Instrucciones de Instalación

### 1. Clonar el Repositorio
Primero, clona el repositorio del proyecto desde GitHub:

```bash
git clone https://github.com/JkVely/SIR-Model.git
cd SIR-Model
```

### 2. Configurar JavaFX
Asegúrate de que JavaFX está configurado correctamente en tu entorno. Si estás utilizando un IDE como IntelliJ IDEA o Eclipse, puedes seguir las instrucciones específicas para configurar JavaFX:

IntelliJ IDEA:

Ve a File > Project Structure.
En la sección Libraries, añade el directorio donde descargaste JavaFX.
Configura las opciones de ejecución para incluir los módulos de JavaFX (por ejemplo, --module-path /path/to/javafx-sdk/lib --add-modules javafx.controls,javafx.fxml).
Eclipse:

Ve a Project > Properties > Java Build Path.
Añade el directorio donde descargaste JavaFX a las Libraries.
Configura las opciones de ejecución en Run Configurations para incluir los módulos de JavaFX.

### 3. Compilar y Ejecutar el Proyecto
Compila y ejecuta el proyecto utilizando tu IDE o desde la línea de comandos. Asegúrate de incluir los módulos de JavaFX en la línea de comandos:

```bash
javac --module-path /path/to/javafx-sdk/lib --add-modules javafx.controls,javafx.fxml -d out src/*.java
java --module-path /path/to/javafx-sdk/lib --add-modules javafx.controls,javafx.fxml -cp out Main
```

4. Ejecutar la Aplicación
Si todo está configurado correctamente, deberías poder ejecutar la aplicación y ver la interfaz gráfica del modelo SIR.

Resolución de Problemas
Error de Módulo No Encontrado: Asegúrate de que la ruta al SDK de JavaFX es correcta y está configurada en las opciones de ejecución.
Problemas de Compilación: Verifica que estás utilizando la versión correcta del JDK y que todas las dependencias están configuradas.
Conclusión
Siguiendo estos pasos, deberías poder instalar y ejecutar el proyecto SIR-Model en tu entorno local. Si tienes alguna pregunta o encuentras algún problema, no dudes en abrir un [issue](https://github.com/JkVely/SIR-Model/issues) en el repositorio.

¡Disfruta explorando la simulación del modelo SIR!