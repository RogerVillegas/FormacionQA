# Entregable Semana 1 - Documento de Pruebas

## Objetivo

Definir una matriz basica de pruebas funcionales para una web demo de e-commerce, centrada en los flujos de login, registro, busqueda, carrito de compra y checkout simulado.

## Alcance

- Login de usuarios
- Registro de nuevos usuarios
- Busqueda de productos
- Gestion basica del carrito
- Checkout simulado

## Suposiciones

- La web dispone de catalogo de productos y cuentas de usuario.
- El checkout es simulado y no requiere procesar un pago real.
- Los mensajes de error y confirmacion deben mostrarse de forma visible para el usuario.

## Matriz de pruebas

| Historia de usuario | Criterio de aceptacion | Caso de prueba | Escenario Gherkin | Resultado esperado | Prioridad |
| --- | --- | --- | --- | --- | --- |
| Como usuario registrado, quiero iniciar sesion para acceder a mi cuenta. | El sistema permite el acceso con credenciales validas. | Iniciar sesion con correo y contrasena validos. | Dado que el usuario esta en la pantalla de login<br>Cuando ingresa un correo y una contrasena validos<br>Entonces accede correctamente a su cuenta | El usuario accede correctamente a su cuenta y visualiza su area privada o la home autenticada. | Alta |
| Como usuario registrado, quiero iniciar sesion para acceder a mi cuenta. | El sistema informa cuando las credenciales son incorrectas. | Intentar iniciar sesion con contrasena incorrecta. | Dado que el usuario esta en la pantalla de login<br>Cuando ingresa un correo valido y una contrasena incorrecta<br>Entonces el sistema muestra un mensaje de error y no inicia sesion | El sistema muestra un mensaje de error y no inicia sesion. | Alta |
| Como usuario registrado, quiero iniciar sesion para acceder a mi cuenta. | El sistema valida campos obligatorios. | Intentar iniciar sesion dejando correo y/o contrasena vacios. | Dado que el usuario esta en la pantalla de login<br>Cuando intenta iniciar sesion con campos obligatorios vacios<br>Entonces el sistema marca los campos requeridos y bloquea el acceso | El sistema marca los campos requeridos y bloquea el acceso. | Media |
| Como nuevo usuario, quiero registrarme para poder comprar. | El sistema crea una cuenta con datos validos y obligatorios completos. | Completar el formulario de registro con datos validos. | Dado que el usuario esta en la pantalla de registro<br>Cuando completa el formulario con datos validos<br>Entonces el sistema crea la cuenta y muestra confirmacion | La cuenta se crea correctamente y se muestra mensaje de confirmacion o inicio de sesion automatico. | Alta |
| Como nuevo usuario, quiero registrarme para poder comprar. | El sistema evita duplicar cuentas con el mismo correo. | Intentar registrarse con un correo ya existente. | Dado que el usuario esta en la pantalla de registro<br>Cuando intenta registrarse con un correo ya existente<br>Entonces el sistema informa que el correo ya esta en uso | El sistema informa que el correo ya esta en uso y no crea una nueva cuenta. | Alta |
| Como nuevo usuario, quiero registrarme para poder comprar. | El sistema valida consistencia y obligatoriedad de datos. | Intentar registrarse con contrasenas no coincidentes o campos obligatorios vacios. | Dado que el usuario esta en la pantalla de registro<br>Cuando completa datos invalidos o deja campos obligatorios vacios<br>Entonces el sistema muestra validaciones y no permite completar el registro | El sistema muestra validaciones en pantalla y no permite completar el registro. | Media |
| Como comprador, quiero buscar productos para localizar articulos de interes. | El sistema devuelve resultados cuando existen coincidencias. | Buscar un producto existente por nombre o palabra clave. | Dado que el usuario esta en la pagina de catalogo<br>Cuando busca un producto existente por nombre o palabra clave<br>Entonces el sistema muestra resultados relacionados | El sistema muestra un listado con productos relacionados a la busqueda. | Alta |
| Como comprador, quiero buscar productos para localizar articulos de interes. | El sistema informa cuando no hay coincidencias. | Buscar un producto inexistente. | Dado que el usuario esta en la pagina de catalogo<br>Cuando busca un producto inexistente<br>Entonces el sistema muestra que no hay resultados | El sistema muestra "sin resultados" o equivalente sin producir errores. | Media |
| Como comprador, quiero anadir productos al carrito para preparar mi compra. | El sistema permite agregar productos desde el catalogo o la ficha del producto. | Anadir un producto disponible al carrito. | Dado que el usuario visualiza un producto disponible<br>Cuando pulsa la opcion de anadir al carrito<br>Entonces el producto se agrega y el resumen del carrito se actualiza | El producto se agrega correctamente y el contador o resumen del carrito se actualiza. | Alta |
| Como comprador, quiero gestionar mi carrito antes de comprar. | El sistema permite modificar cantidades o eliminar productos. | Cambiar la cantidad de un producto o eliminarlo del carrito. | Dado que el usuario tiene productos en el carrito<br>Cuando modifica la cantidad o elimina un producto<br>Entonces el carrito recalcula importes y refleja el cambio | El carrito recalcula importes y refleja el cambio realizado. | Alta |
| Como comprador, quiero finalizar mi compra mediante un checkout simulado. | El sistema permite iniciar checkout cuando el carrito contiene productos. | Acceder al checkout con al menos un producto en el carrito. | Dado que el usuario tiene al menos un producto en el carrito<br>Cuando accede al checkout<br>Entonces el sistema muestra el resumen del pedido y el formulario necesario | El sistema muestra el flujo de checkout con resumen de pedido y datos necesarios. | Alta |
| Como comprador, quiero finalizar mi compra mediante un checkout simulado. | El sistema valida la informacion obligatoria antes de confirmar el pedido. | Intentar continuar el checkout con datos obligatorios incompletos. | Dado que el usuario esta en el checkout<br>Cuando intenta continuar con datos obligatorios incompletos<br>Entonces el sistema muestra validaciones y bloquea la confirmacion | El sistema muestra validaciones y no permite confirmar el pedido. | Alta |
| Como comprador, quiero finalizar mi compra mediante un checkout simulado. | El sistema confirma el pedido cuando los datos son validos. | Completar el checkout con datos validos y confirmar el pedido. | Dado que el usuario esta en el checkout con datos validos<br>Cuando confirma el pedido<br>Entonces el sistema muestra la confirmacion de compra y una referencia final | El sistema muestra mensaje de compra/pedido confirmado y genera referencia o resumen final. | Alta |

## Observaciones

- Esta matriz puede adaptarse facilmente a una web real o demo como una tienda online de pruebas.
- Si quieres, el siguiente paso puede ser convertir esta matriz en casos de prueba mas detallados con `ID`, `precondiciones`, `pasos` y `datos de prueba`.
