# Punto Táctico

> Polígono de tiro láser recreativo: se practica puntería con réplicas adaptadas a láser, sin munición real, frente a escenarios proyectados.

## Purpose

Mejorar el sistema que ya funciona hasta convertirlo en una experiencia completa para el usuario, instalable en centros comerciales y repetible en varias sedes.

## People and actors

- Jugadores: familias, jóvenes, empresas, cumpleaños, torneos y entrenamiento de seguridad.
- Personal de sede: operador técnico e instructor.
- Dos socios responsables del software y del negocio.

## Problem or opportunity

El sistema actual permite jugar en 5 puestos frente a una pantalla compartida. Falta identificar con seguridad qué jugador hizo cada disparo, y dar seguimiento a los usuarios entre una visita y otra.

## Direction

- Software nuevo para crear escenarios únicos, hechos por el personal con un editor y también generados por el programa.
- Interfaz de usuarios: ingreso, ranking, puntajes, reservas, torneos y estadísticas.
- Identificar qué jugador hizo cada disparo.
- Armas inalámbricas.
- Tokens dentro del juego, sobre blockchain: sirven para participar en escenarios y se ganan según la puntuación.
- Pasar el sistema de Windows a Linux.
- El software nuevo se conecta con el actual y también lo reemplaza.
- Usuario contra usuario, con chalecos con sensores.
- En estudio: modalidad para niños con elementos como arco y flecha o resortera, sin réplicas de armas de fuego.

## Boundaries and non-goals

- El repositorio abarca el software y el negocio.
- Es público, también sus ramas y propuestas de cambio: no se suben contraseñas, datos personales, nombres de los autores ni código cuyos derechos no estén confirmados.

## Constraints and principles

- No usar el láser de la pantalla entre personas: puede dañar la vista.
- Usuario contra usuario requiere emisores seguros para la vista y pruebas aprobadas antes de abrir.
- Los datos personales no se guardan en la blockchain.
- No registrar como hecho o decidido nada que los socios no hayan confirmado.

## Evidence and assumptions

Observado en los archivos y registros del sistema actual:

- El juego está compilado para Windows con Unreal Engine 5.8.2. Una versión anterior usaba Unity.
- La detección del láser es un programa aparte, en Python 3.10, que entrega los disparos al juego por HTTP.
- Hay una misión para un tirador y una galería de 5 puestos a 15, 20 o 25 metros.
- La galería ya tiene menú del operador, nombre por tirador, puntos por zona, precisión, ganador, pantalla por puesto y fondos intercambiables.
- La galería asigna cada disparo según la franja de pantalla donde cae, no según el arma.
- Incluye un modo de prueba con ratón, sin armas ni láser.
- Equipo actual: Intel Core i9-14900KF, 64 GB de memoria y Windows 11 Pro.

Informado por los socios, sin comprobar en los archivos:

- Armas: pistola, escopeta y 3 tipos de fusil, con sistema de gas; tienen batería, cable y placa, y los fusiles disparan en ráfaga.

Sin localizar: el proyecto original de Unreal, necesario para modificar el juego o compilarlo para Linux.

## First iteration

Demostración para el 15 de enero de 2027.

### Outcome

Una persona ingresa, recibe tokens de prueba, juega en la galería actual, gana tokens según su puntuación y aparece en el ranking.

### Governing uncertainty

Si los resultados de la galería actual pueden pasar a la nueva interfaz de usuarios sin modificar el juego.

### Hypothesis

La galería ya muestra los puntos de cada puesto en el navegador, así que la nueva interfaz podría leerlos.

### Smallest test

Abrir la galería en modo ratón, jugar una tanda y comprobar si sus puntos se pueden leer desde otro programa.

### Scope

Incluye ingreso, tokens de prueba sin valor, puntaje por jugador, recompensa y ranking. Excluye dinero real, modificar armas, Linux, el editor de escenarios, usuario contra usuario y la modalidad para niños.

### Proof

- Dos personas completan el recorrido sin ayuda técnica.
- Los puntos del ranking coinciden con los de la galería.
- El saldo de tokens coincide con lo recibido, gastado y ganado.

### Stop / revisit

Si la galería no permite leer sus puntos, se registrarán a mano en la demostración y se revisará el método.

### Owner / authority

Cualquiera de los dos socios.

### Tracker / return

Esta sección, hasta abrir una tarea en el repositorio.

## Open questions

- Dónde está el proyecto original de Unreal.
- Qué derechos existen sobre cada parte del sistema actual.
- Modelo de cámara, y potencia y clase del láser.
- Si los tokens se podrán transferir o convertir, y en qué red funcionarán.
- Para qué se usarán ZKProof y la base de datos cifrada.
- Cómo se identificará cada arma.
- En qué orden el software nuevo reemplaza al actual.

## Authority

Cualquiera de los dos socios puede aceptar o cambiar esta definición.
