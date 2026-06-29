# Issue 1:

<img width="1100" height="600" alt="image" src="https://github.com/user-attachments/assets/373ef03a-f517-406d-87a9-78f7838ec364" />

Esto es un problema de seguridad: Docker está copiando todo el contexto del directorio a la imagen, lo cual podría contener información sensible. En este caso, estamos copiando el .env, que contiene una credencial de desarrollo `DB_PASSWORD=postgres`. Además de ser una credencial, es redundante, pues el docker_compose.yml ya rescata una version inicial vacía: 

```
simulacion:
  build: ./services/simulacion
  env_file:
    - ./services/simulacion/.env
```

Para arreglar esto, podemos crear un .dockerignore justamente para evitar cargar el .env, siendo que el compose inyectará las variables de entorno de todas formas.

```
node_modules
.env
.git
.gitignore
coverage
```
Lo mismo se hizo para todos los servicios. Esto reduce el riesgo de exponer información sensible dentro de la imagen Docker y evita incluir archivos innecesarios en el contexto de build, manteniendo la imagen más segura y liviana sin afectar la funcionalidad del sistema.


# Issue 2

<img width="895" height="600" alt="image" src="https://github.com/user-attachments/assets/30f720a2-e88d-4c10-a61c-8b58a8af35c9" />

Es también un problema de seguridad. Actualmente, la configuración de CORS permite solicitudes desde cualquier origen, lo que significa que cualquier sitio web podría intentar interactuar con nuestra API desde el navegador del usuario.

Esto aumenta innecesariamente la superficie de ataque, ya que no se restringe el acceso únicamente a la aplicación frontend esperada.

Para corregirlo, se restringe el acceso únicamente al frontend de la aplicación en desarrollo:

```
app.use(
  cors({
    origin: "http://localhost:5173",
  }),
);
```


Esta configuración reduce la posibilidad de ataque al limitar el acceso desde el navegador únicamente a un origen confiable. Esto no afecta la comunicación entre microservicios ni integraciones backend, ya que CORS solo aplica a clientes en navegador, por lo que el funcionamiento del sistema se mantiene intacto.



A pesar de que ambos issues eran de importancia alta, también decían "make sure", es decir que si bien se entendió el riesgo de seguridad en el codigo, y se tomaron pasos para mitigarlo, estás no dejarán de aparecer, y por ende, no se pueden marcar como resueltas en SonarQ.