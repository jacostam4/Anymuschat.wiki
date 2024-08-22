# Requerimientos Funcionales - Anymuschat

## 1. Generación de Código Único
| **ID**  | **Funcionalidad**                | **Descripción**                                                                                              | **Prioridad** | **Validación**                                                                                     |
|---------|----------------------------------|--------------------------------------------------------------------------------------------------------------|---------------|----------------------------------------------------------------------------------------------------|
| RF-001  | Generación de Código Único       | El sistema debe generar un código único para cada usuario al ingresar en la aplicación.        | Alta          | El código debe ser alfanumérico y único para cada usuario.                                          |

## 2. Compartir Código Único

| **ID**  | **Funcionalidad**                | **Descripción**                                                                                              | **Prioridad** | **Validación**                                                                                     |
|---------|----------------------------------|--------------------------------------------------------------------------------------------------------------|---------------|----------------------------------------------------------------------------------------------------|
| RF-002  | Compartir Código Único           | Los usuarios deben poder compartir su código único con otros usuarios.                                       | Alta          | El sistema debe permitir copiar y compartir el código a través de diversas plataformas.            |

## 3. Aceptar Solicitud de Chat

| **ID**  | **Funcionalidad**                | **Descripción**                                                                                              | **Prioridad** | **Validación**                                                                                     |
|---------|----------------------------------|--------------------------------------------------------------------------------------------------------------|---------------|----------------------------------------------------------------------------------------------------|
| RF-011  | Aceptar Solicitud de Chat        | Los usuarios deben poder aceptar una solicitud de chat cuando reciban un código único de otro usuario.        | Alta          | El chat debe iniciarse solo si el usuario acepta la solicitud, con la conexión establecida en tiempo real. |

## 4. Inicio de Chat Anónimo

| **ID**  | **Funcionalidad**                | **Descripción**                                                                                              | **Prioridad** | **Validación**                                                                                     |
|---------|----------------------------------|--------------------------------------------------------------------------------------------------------------|---------------|----------------------------------------------------------------------------------------------------|
| RF-003  | Inicio de Chat Anónimo           | El sistema debe permitir iniciar un chat ingresando el código único de otro usuario.                         | Alta          | El chat debe iniciarse solo si el código es válido y no está en uso.                                |

## 5. Intercambio de Mensajes

| **ID**  | **Funcionalidad**                | **Descripción**                                                                                              | **Prioridad** | **Validación**                                                                                     |
|---------|----------------------------------|--------------------------------------------------------------------------------------------------------------|---------------|----------------------------------------------------------------------------------------------------|
| RF-004  | Intercambio de Mensajes          | Los usuarios deben poder intercambiar mensajes de texto en tiempo real dentro del chat.                      | Alta          | Los mensajes deben ser entregados instantáneamente y ser visibles para ambas partes del chat.      |

## 6. Intercambio de Imágenes y Fotos

| **ID**  | **Funcionalidad**                | **Descripción**                                                                                              | **Prioridad** | **Validación**                                                                                     |
|---------|----------------------------------|--------------------------------------------------------------------------------------------------------------|---------------|----------------------------------------------------------------------------------------------------|
| RF-005  | Intercambio de Imágenes y Fotos  | Los usuarios deben poder enviar y recibir imágenes y fotos en el chat.                                       | Alta          | Las imágenes deben visualizarse correctamente y eliminarse con el historial al finalizar el chat.  |

## 7. Intercambio de Documentos

| **ID**  | **Funcionalidad**                | **Descripción**                                                                                              | **Prioridad** | **Validación**                                                                                     |
|---------|----------------------------------|--------------------------------------------------------------------------------------------------------------|---------------|----------------------------------------------------------------------------------------------------|
| RF-006  | Intercambio de Documentos        | Los usuarios deben poder enviar y recibir documentos (PDF, Word, etc.) en el chat.                           | Media         | Los documentos deben ser accesibles y descargables mientras el chat esté activo.                   |

## 8. Intercambio de Audios

| **ID**  | **Funcionalidad**                | **Descripción**                                                                                              | **Prioridad** | **Validación**                                                                                     |
|---------|----------------------------------|--------------------------------------------------------------------------------------------------------------|---------------|----------------------------------------------------------------------------------------------------|
| RF-007  | Intercambio de Audios            | Los usuarios deben poder enviar y recibir mensajes de audio.                                                 | Alta          | Los audios deben reproducirse correctamente y eliminarse cuando el chat finalice.                 |

## 9. Cierre Automático del Chat

| **ID**  | **Funcionalidad**                | **Descripción**                                                                                              | **Prioridad** | **Validación**                                                                                     |
|---------|----------------------------------|--------------------------------------------------------------------------------------------------------------|---------------|----------------------------------------------------------------------------------------------------|
| RF-008  | Cierre Automático del Chat       | El sistema debe cerrar automáticamente la sesión del chat cuando uno de los usuarios salga del chat.         | Alta          | Al cerrarse el chat, debe eliminarse todo el historial de la conversación.                          |

## 10. Eliminación de Historial

| **ID**  | **Funcionalidad**                | **Descripción**                                                                                              | **Prioridad** | **Validación**                                                                                     |
|---------|----------------------------------|--------------------------------------------------------------------------------------------------------------|---------------|----------------------------------------------------------------------------------------------------|
| RF-009  | Eliminación de Historial         | Todo el historial de la conversación debe eliminarse automáticamente cuando se cierra el chat.               | Alta          | No debe quedar rastro de la conversación en la aplicación ni en los dispositivos de los usuarios.  |

## 11. Garantía de Anonimato

| **ID**  | **Funcionalidad**                | **Descripción**                                                                                              | **Prioridad** | **Validación**                                                                                     |
|---------|----------------------------------|--------------------------------------------------------------------------------------------------------------|---------------|----------------------------------------------------------------------------------------------------|
| RF-010  | Garantía de Anonimato            | La aplicación no debe almacenar ninguna información personal identificable.                                  | Alta          | Ningún dato personal o identificador debe ser visible o almacenado durante o después de la sesión. |