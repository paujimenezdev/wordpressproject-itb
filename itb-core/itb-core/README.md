# ITB Core

Plugin de WordPress con los shortcodes del portal de restaurantes: inicio, listado, "para ti", login/registro, mi restaurante, crear/editar y ficha con puntuaciones. Estilo liquid glass.

## Shortcodes

| Shortcode | Para qué sirve | Atributos |
|---|---|---|
| `[itb_home]` | Buscador, restaurantes más famosos y patrocinadores | `limit="5"` (cuántos restaurantes) |
| `[itb_restaurants]` | Listado con filtros y pestaña "For you" | `per_page="9"` |
| `[itb_restaurant]` | Ficha con puntuaciones y reseñas | `id="123"` (opcional) |
| `[itb_auth]` | Inicio de sesión y registro | `only_login="no"`, `title=""` |
| `[itb_login]` | Solo inicio de sesión | – |
| `[itb_my_reviews]` | Restaurantes que el usuario ha reseñado, con sus puntuaciones y enlace para editar | `limit="24"` |
| `[itb_visited]` | Restaurantes visitados (se marcan solos al dejar una reseña) | `limit="24"` |
| `[itb_my_restaurant]` | Panel del propietario | – |
| `[itb_restaurant_form]` | Crear o editar restaurante | – |
| `[itb_sponsor]` | Un patrocinador aleatorio | – |
| `[itb_sidebar]` | Menú lateral básico | – |
| `[itb_sidebar_nav]` | Menú lateral funcional | `title="Portal"`, `show_user="yes"` |

### Notas

- **Visitados**: no se guarda nada aparte. Un restaurante cuenta como visitado si el usuario tiene una reseña aprobada en él. Aparece la insignia "Visited" en las tarjetas y en la ficha, y el listado en `[itb_visited]`. Si se borra la reseña, deja de estar visitado.
- **`[itb_restaurant]`**: la ficha ya se muestra sola en la página de cada restaurante. Usa `id` solo si quieres mostrarla en otra página.
- **`[itb_sidebar_nav]`**: marca la página activa, cambia según el rol del usuario (cliente, propietario, administrador), muestra avatar y rol, y se despliega como menú en móvil (menos de 900px). Con `show_user="no"` se oculta la cabecera de usuario.

## Páginas necesarias

El plugin localiza cada página buscando su shortcode en el contenido. Crea estas páginas:

| Página | Contenido |
|---|---|
| Inicio | `[itb_home]` |
| Restaurantes | `[itb_restaurants]` |
| Acceso | `[itb_auth]` |
| Visitados | `[itb_visited]` |
| Mis reseñas | `[itb_my_reviews]` |
| Mi restaurante | `[itb_my_restaurant]` |
| Crear/editar restaurante | `[itb_restaurant_form]` |

Si falta alguna, los enlaces del menú irán a la página de inicio.

## Ajustes de WordPress

- Para que se puedan registrar usuarios: **Ajustes → Generales → Cualquiera puede registrarse**.
- Roles: los usuarios registrados como propietario reciben el rol `itb_owner`; el resto, `subscriber`.

## Contenido personalizado

- **Restaurantes** (`itb_restaurant`): título, descripción, imagen destacada y ubicación.
- **Patrocinadores** (`itb_sponsor`): título, imagen y enlace (URL).
- **Reseñas**: se guardan como comentarios de tipo `itb_review`, con puntuaciones de comida, servicio y ambiente (1 a 5).

## Estructura

```
itb-core/
├── itb-core.php                      Archivo principal del plugin
├── README.md
├── assets/
│   ├── itb-core.css                  Estilos
│   └── itb-core.js                   Scripts (login, vista previa, menú móvil)
└── includes/
    ├── class-itb-data.php            Tipos de contenido, roles y puntuaciones
    ├── class-itb-handlers.php        Acciones de formularios
    └── class-itb-shortcodes.php      Shortcodes
```
