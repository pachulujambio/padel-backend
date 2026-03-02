"Actúa como un desarrollador Senior de Python. Necesito crear un backend con FastAPI y PostgreSQL para una app de gestión de pádel.

  Requerimientos Core:

  Modelos: Jugador (nombre, nivel 1-100, email), Sesión (fecha, canchas), Partido (jugadores, resultado), Preferencias (id_jugador1,
  id_jugador2, tipo: 'favo'/'evitar').

  Algoritmo de Matchmaking: Implementar una función que reciba una lista de jugadores (4 u 8) y genere parejas optimizando:

  Que la suma de niveles sea pareja.

  Respetar preferencias (evitar/fomentar duplas).

  Minimizar la repetición de parejas según el historial de la DB.

  Sistema de Elo/Rating: Actualizar el puntaje (1-100) basado en victorias/derrotas.

  Auth: Sistema simple para Admin (crear sesión, cargar resultados) y acceso público de lectura.

  Email: Integración para enviar resumen de estadísticas post-partido.

  Genera el esquema de base de datos con SQLAlchemy y los endpoints CRUD básicos." además armame un documento para pasarle a un frontend así ya
   tiene los endpoints en cuenta. Podes mejorar lo que creas necesario. Crear el backend en @backend\# padel-backend
