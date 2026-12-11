# Juego (Proyecto en Godot 4.7 - 2D)

Este documento explica de forma sencilla cómo usar **GitHub** para descargar el proyecto, recibir los cambios nuevos y subir los tuyos.

---

## ¿Qué es GitHub?

Piensa en GitHub como una **carpeta en la nube** (parecida a Google Drive) pensada para guardar proyectos.  
La ventaja es que **guarda un historial de todos los cambios** que hacemos, así que podemos trabajar en el mismo juego sin perder nada ni pasarnos archivos por correo o WhatsApp.

---

## Antes de empezar (solo la primera vez)

1. Instala **Git** en tu computadora: [https://git-scm.com/downloads](https://git-scm.com/downloads) (dale "Siguiente" a todo).
2. Abre una terminal (en Windows puedes buscar **PowerShell** o **Git Bash**).
3. Configura tu nombre y correo (solo se hace una vez):
   ```bash
   git config --global user.name "TuNombre"
   git config --global user.email "tu-correo@ejemplo.com"
   ```
4. Descarga el proyecto en tu computadora:
   ```bash
   git clone https://github.com/AlanOlea06/Juego.git
   ```
   Esto creará una carpeta llamada `Juego` con todos los archivos del proyecto.

---

## Cómo actualizar el proyecto (bajar cambios nuevos)

**Antes de empezar a trabajar en Godot**, abre la terminal dentro de la carpeta `Juego` y ejecuta:

```bash
git pull
```

Esto descarga los cambios más recientes que haya subido otra persona para que trabajes siempre con la última versión.

---

## Cómo subir tus cambios

Cuando termines de hacer cambios en Godot y los hayas guardado, abre la terminal dentro de la carpeta `Juego` y ejecuta estos **3 comandos en orden**:

1. **Preparar todos tus cambios:**
   ```bash
   git add .
   ```

2. **Guardar tus cambios con un mensaje corto** que explique qué hiciste:
   ```bash
   git commit -m "Agregué el personaje principal"
   ```
   *(Cambia el texto entre comillas por una descripción breve de lo que hiciste).*

3. **Subir los cambios a GitHub:**
   ```bash
   git push
   ```

¡Listo! Tus cambios ya estarán disponibles en GitHub para todos.

---

## Resumen rápido

| ¿Qué quiero hacer? | Comando |
| --- | --- |
| Descargar el proyecto (solo la primera vez) | `git clone https://github.com/AlanOlea06/Juego.git` |
| Bajar los últimos cambios | `git pull` |
| Preparar mis cambios | `git add .` |
| Guardar mis cambios con mensaje | `git commit -m "Qué cambié"` |
| Subir mis cambios a GitHub | `git push` |

---

## Consejos rápidos

- **Haz `git pull` antes de empezar** a editar en Godot para evitar conflictos.
- **Sube tus cambios seguido** (por ejemplo, al terminar una escena o al final del día).
- **Escribe mensajes claros** en el `commit` para saber qué se cambió en cada subida.
