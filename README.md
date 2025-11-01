

## ¿Cuál es la diferencia entre autenticación y autorización?
La autenticación es el proceso de verificar la identidad de un usuario para confirmar que es quien dice ser, usualmente mediante credenciales como usuario y contraseña. Por otro lado, la autorización ocurre después de la autenticación y determina a qué recursos o acciones tiene permiso de acceder ese usuario ya identificado.


## ¿Cuál es la función del token JWT en la guía?
El token JWT funciona como una credencial digital que el backend entrega al cliente tras un login exitoso. Su función es permitir que el cliente demuestre su identidad en futuras peticiones a rutas protegidas. Esto habilita un sistema de autorización seguro y sin estado, donde el servidor verifica el token para conceder o denegar el acceso a sus recursos.