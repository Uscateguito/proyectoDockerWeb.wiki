# Funcionamiento de JWT

## Se crearon algunas nuevas clases para gestionar JWT, simplificadas de la siguiente manera por paquetes:

El paquete auth se encarga de la gestión de los usuarios que se loggean y se registran, por lo tanto, cuenta con las siguientes clases:

- authResponse: Clase que envía tokens JWT al cliente
- loginRequest: Clase que mapea la petición de login del cliente
- RegisterRequest: Clase que mapea la petición de register del cliente
- AuthService: Clase encargada de la creación de los usuarios en base de datos y de la validación de los usuarios una vez fueron creados con el authenticationManager (Clase intimamente relacionada con ApplicationConfig del paquete security)
- AuthController: Controlador rest que recibe las peticiones para crear nuevos usuarios o loggear los ya existentes.

<hr>

El paquete entidades tuvo una pequeña variación en sus clases Admin y Persona, que ahora implementan un "UserDetails" que es la interfaz encargada de relacionar el AuthenticationManager (nombrado atrás, con el ApplicationConfig, para poder acceder a la app)

<hr>

El paquete jwt, tiene dos clases relacionadas, pero diferentes:

- JwtAuthenticationFilter: Se encarga de filtrar el JsonToken enviado, de modo que filtra el token indicando si es algo válido, o si directamente es inválido

- JwtService: Se encarga de generar los tokens, los cuales contienen en su payload: fecha de inicio, fecha de expiración y sujeto. Pero también puede incluir otros atributos.

<hr>

Finalmente, el paquete security se encarga de las configuraciones que hacen funcionar al resto del sistema:

- ApplicationConfig: Se encarga de gestionar el tipo de encriptación que se utilizará, la manera en la que se hará la autenticación (recibe el username del request en su método UserDetailsService), y el tipo de encriptación que utilizará para desencriptar contraseñas.

- SecurityConfig: Se encarga de gestionar los permisos y las rutas, para que estas sean públicas o privadas en relación a los roles y la autenticación.



