# Testing de API – GrowSmart AI / Healthy Little Ones (Backend Node.js)

Testing manual de la API REST de una app de seguimiento nutricional infantil, desarrollada en Node.js + Express + MongoDB como proyecto académico en ORT. La app evalúa el crecimiento de niños de 0 a 5 años según los estándares de la OMS y maneja tres roles: padre, médico y nutricionista.

## Resultados

| Casos de prueba | OK | Falla | Bloqueado | Pendiente |
|---|---|---|---|---|
| 71 | 53 | 15 | 2 | 1 |

**21 bugs de backend documentados:** 
-1 crítico, 
-6 de severidad alta, 
-8 media,
-6 baja.

## Alcance

| Módulo | Casos | Qué se probó |
|---|---|---|
| Autenticación | 17 | Registro, login, JWT, códigos de invitación por rol, validaciones |
| Pacientes | 15 | Alta, edición y baja de hijos; validación de datos; permisos por recurso |
| Evaluación OMS | 10 | Cálculo de Z-scores, niveles de riesgo y planes nutricionales |
| Asignación | 7 | Asignar y desasignar médico/nutricionista; qué puede ver cada rol |
| Usuarios | 6 | Listado de profesionales, edición de perfil, restricción de roles |
| Tiendas | 6 | Búsqueda de tiendas cercanas por geolocalización y filtros |
| IA | 4 | Orientación nutricional con IA y control de acceso |
| Historial | 3 | Acceso al historial de mediciones según el rol |
| Seguridad | 3 | Rutas que deberían requerir autenticación |

Tipos de prueba: casos positivos y negativos, validación de campos, códigos de estado HTTP y autorización por rol y por recurso (que un usuario no pueda ver ni editar datos ajenos).

## Herramientas
- **Postman**: ejecución de requests, environments con variables (baseUrl, tokens e IDs por rol) y autenticación Bearer Token.
- **Excel**: plan de pruebas, registro de resultados y reporte de bugs con severidad, pasos para reproducir y resultado esperado.

## Bugs destacados

| ID | Severidad | Bug | Estado |
|---|---|---|---|
| BUG-01 | Crítica | El login devolvía el hash de la contraseña en la respuesta | Corregido |
| BUG-02 | Alta | Las rutas de métricas se podían usar sin iniciar sesión | Abierto |
| BUG-05 | Alta | Un niño con obesidad recibía el plan nutricional de bajo peso | Abierto |
| BUG-08 | Alta | Los mayores de 5 años siempre salían con "riesgo bajo", sin importar el peso | Abierto |
| BUG-09 | Media | Se aceptaban fechas de nacimiento futuras (2030) o inexistentes (30 de febrero) | Abierto |
| BUG-11 | Media | Registrarse sin nombre devolvía un error 500 | Corregido |
| BUG-12 | Media | Un ID con formato inválido devolvía un error 500 en vez de 400 | Abierto |

El detalle completo de casos y bugs está en la planilla de este repositorio.

