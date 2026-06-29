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
Lo mismo se hizo para todos los servicios.


# Issue 2

<img width="895" height="600" alt="image" src="https://github.com/user-attachments/assets/30f720a2-e88d-4c10-a61c-8b58a8af35c9" />

Es tambien un problema de seguridad. Eso significa que cualquier sitio web puede interactuar con nuestra API, lo cual es demasiado permisivo.
