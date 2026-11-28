# 🦉 UNAL Diner: MesaFlow — Manual de Usuario

**UNAL Diner** es un videojuego de gestión de tiempo y servicio de comedor ambientado en los restaurantes universitarios de la Universidad Nacional de Colombia (UNAL). Toma el rol del búho mesero y atiende a la comunidad estudiantil antes de que se agote el tiempo de cada turno.

---

## 📋 Requisitos e Instalación

### Ejecutar desde el código fuente (Godot Engine)
1. Descarga e instala **Godot Engine 4.x** (recomendado: Godot 4.3 o superior).
2. Clona este repositorio en tu equipo:
   ```bash
   git clone [https://github.com/Alejandrox27/unal-diner-mesaflow.git](https://github.com/Alejandrox27/unal-diner-mesaflow.git)
   ```
3. Abre **Godot Engine**, haz clic en **Importar**, navega hasta la carpeta `unal-diner-mesaflow` y selecciona el archivo `project.godot`.
4. Presiona **`F5`** (o el botón **Reproducir** en la esquina superior derecha) para iniciar el juego.

---

## 🎮 Cómo Jugar

### Objetivo
Alcanzar o superar la **meta de puntaje** de cada comedor antes de que el reloj del turno llegue a cero, completando los **5 niveles** del campus.

### Controles
El juego se controla completamente con el **ratón (clic izquierdo)**:

| Zona / Elemento | Acción al hacer clic |
| :--- | :--- |
| **Puerta / Fila de entrada** | El búho camina hacia la entrada, recibe al primer estudiante de la fila y lo escolta automáticamente hasta una mesa libre. *(Mientras acompaña a un cliente, los demás clics permanecen bloqueados hasta sentarlo).* |
| **Cocina** | Recoge el pedido listo con mayor prioridad (clientes VIP tienen prioridad sobre estudiantes regulares). |
| **Mesa ocupada (con plato en mano)** | Entrega el pedido al comensal, suma puntos y deja la mesa sucia tras finalizar. |
| **Mesa sucia** | Recoge la loza sucia y la apila en el ala del búho (**máximo 3 platos** a la vez). |
| **Lavaplatos** | Lava toda la loza sucia que lleva el búho, liberando sus manos y otorgando puntos adicionales. |
| **Botón `Deshacer`** | Revierte la última acción completada (sentar, servir, recoger loza o lavar), siempre que el búho tenga las manos libres y no esté escoltando a un cliente. |
| **Suelo del comedor** | Desplaza libremente al búho hacia cualquier punto dentro del salón. |

---

## ⭐ Sistema de Puntuación y Penalizaciones

* **Atender estudiante regular:** `+100 pts`
* **Atender cliente VIP:** `+150 pts` *(aparecen destacados en la fila y tienen prioridad en cocina)*
* **Lavar loza sucia:** `+25 pts` por cada plato lavado
* **Cliente sentado pierde la paciencia:** `-50 pts` *(el estudiante se retira enojado y libera la mesa)*
* **Estudiante en fila pierde la paciencia:** `-30 pts` *(abandona la entrada)*

---

## 🏛️ Niveles del Campus (Comedores UNAL)

A medida que superas cada turno, la dificultad aumenta con mayor frecuencia de llegada, menor paciencia y más mesas por administrar:

| Nivel | Comedor | Mesas | Duración del Turno | Meta de Puntaje |
| :---: | :--- | :---: | :---: | :---: |
| **1** | Comedor de Agrarias | 4 | 65 s | 700 pts |
| **2** | Comedor del NEA | 4 | 75 s | 950 pts |
| **3** | Comedor de la Hemeroteca | 5 | 85 s | 1,200 pts |
| **4** | Comedor del YU | 5 | 95 s | 1,500 pts |
| **5** | Comedor Central (Final) | 6 | 110 s | 2,100 pts |

---

## 💡 Consejos Rápidos

* **No desperdicies viajes al lavaplatos:** Aprovecha que el búho puede cargar hasta **3 platos sucios** simultáneamente para limpiar varias mesas en un solo recorrido.
* **Prioriza la barra de paciencia:** Vigila tanto a los estudiantes que esperan en la puerta como a los que ya están sentados; si la barra se vacía, perderás puntos valiosos para la meta del nivel.
* **Usa `Deshacer` con cabeza:** Si recogiste un plato sucio por error o sentaste a alguien cuando necesitabas liberar espacio, usa `Deshacer` antes de realizar otra acción.
