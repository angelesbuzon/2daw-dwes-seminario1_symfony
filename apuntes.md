# Apuntes

## Preparación del Entorno
Eliminar contenedores de otros proyectos que puedan molestar con `sudo docker stop [id_contenedor]` (el container ID viene en `docker ps`).

Crear proyecto: `symfony new /directorioquesea --webapp`
(Tarda un rato en crear todo.)

Levantar contenedor de los servicios: `docker compose up -d`
Debería estar todo OK en terminal.

Crear base de datos (`app`): `symfony console doctrine:database:create`
Si sale el error `An exception occurred in the driver: could not find driver`, seguramente haya que instalar el módulo de PHP para Postgress con `sudo apt install php-pgsql`.

Si sale el error `An exception occurred while executing a query: SQLSTATE[42P04]: Duplicate database: 7 ERROR:  database "app" already exists`, ya se ha creado la BD y no hace falta hacer nada más.

En el `.env`, en DATABASE_URL=, hay que cambiar el puerto para poder hacer cambios. Automáticamente se asigna el puerto interno del contenedor en Docker, pero para poder ver las cosas tenemos que cambiarlo al puerto local. El puerto local cambia cada vez que se levanta el contenedor, a menos que lo definamos y hagamos estático en el .yml. Podemos comprobar cuáles son si vemos el contenedor en `docker ps`: suele venir 0.0.0.0:[Puerto local]->[Puerto Docker]/tcp

Tenemos la DB lista, pero no la web en sí. Iniciar entorno PHP con `symfony server:start` y acceder a http://127.0.0.1:8000/, saldrá la página por defecto de Symfony

## Creación de la entidad Post 
Solicitamos a Symfony crear una entidad: `symfony console make:entity`.

Seguimos los pasos para ir creando las propiedades de la entidad.

Crear el archivo de migración: `symfony console make:migration`.
Repaso el archivo en `/migrations/`.

Aplicar el archivo de migración a la base de datos: `symfony console doctrine:migrations:migrate`

## Creación del controlador
Crear un controlador con `symfony console make:controller` y seguir los pasos.

Modificar `BlogController.php`: cambiar la ruta de `/blog` a `/`.

En Symfony, cada Entidad (como Post) tiene un Repository asociado. El PostRepository es como un asistente que sabe exactamente dónde están guardados los posts y cómo buscarlos. Para usarlo en el controlador, hay que "inyectarlo" pasándolo como argumento en el método `index()`.

```php
use App\Repository\PostRepository; // Hay que importarlo para poder usarlo

...

#[Route('/', name: 'app_blog')]
    public function index(PostRepository $postRepository): Response
    {
        // Encuéntrame todos los posts, sin criterio de filtro, y muéstramelos en orden descendente según la fecha de publicación
        $posts = $postRepository->findBy([], ['publishedAt' => 'DESC']); 

        return $this->render('blog/index.html.twig', [
            'posts' => $posts,
        ]);
    }
```
Diferencias entre findBy y findOneBy:
1. **findBy()**

Se utiliza cuando esperas obtener una colección (lista) de objetos.
* Resultado: Siempre devuelve un array. Si no encuentra nada, devuelve un array vacío [].
* Uso común: Listar todos los productos de una categoría, buscar usuarios activos, etc.
* Argumentos adicionales: Permite ordenar los resultados, limitar la cantidad y definir un desplazamiento (offset).

Ejemplo de sintaxis:
```php

// Busca todos los usuarios con el nombre 'Juan', ordenados por ID de forma descendente
$usuarios = $repository->findBy(
    ['nombre' => 'Juan'],   // Criterio
    ['id' => 'DESC'],       // Orden (opcional)
    10,                     // Límite (opcional)
    0                       // Offset (opcional)
);
```

2. **findOneBy()**

Se utiliza cuando solo necesitas un único objeto.
* Resultado: Devuelve una sola instancia de la entidad (el primer resultado que coincida) o null si no encuentra nada.
* Uso común: Buscar un usuario por su correo electrónico, buscar un producto por su código único.
* Comportamiento: Aunque existan varios registros que coincidan con el criterio, Doctrine solo recuperará el primero y detendrá la búsqueda.

Ejemplo de sintaxis:
```php
// Busca el primer usuario que tenga este email
$usuario = $repository->findOneBy(['email' => 'juan@example.com']);

if (!$usuario) {
    // Manejar el caso de que no exista
}
```


