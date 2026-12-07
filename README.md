<p align="center"><img src="docs/cover.webp" alt="GEA · Gestión escolar en WordPress" width="880"></p>

# GEA: Gestor Escolar Académico

Prototipo de gestión escolar: lo que empezó como maquetas HTML se convirtió en un tema de WordPress conectado a una base de datos MySQL.

**[Ver el caso de estudio ↗](https://olus-software-robotics-olus1.vercel.app/gea.html) · **[Explorar el prototipo HTML ↗](https://olus-software-robotics-olus1.vercel.app/olus/assets/archive/gea/inicio.html)**** · **[Tema disponible en el repositorio](./gea-theme.zip)**

El prototipo web usa datos de ejemplo; para usar cuentas y datos conectados necesitás la instalación local.

## Cómo probarlo en local

**Necesitás:** una instalación local de WordPress, PHP y MySQL (por ejemplo, con LocalWP o XAMPP).

1. Descargá `gea-theme.zip`, descomprimilo y colocá la carpeta del tema dentro de `wp-content/themes/` de tu instalación de WordPress.
2. En el administrador, abrí **Apariencia → Temas** y activá GEA.
3. Para las funciones que dependen de datos, necesitás el esquema o volcado de la base de datos del proyecto. No hay un archivo SQL independiente en la raíz del repositorio. Usá datos de prueba, no datos de estudiantes.
4. Revisá que `wp-config.php` apunte a tu base MySQL local con tus propias credenciales. No subás ese archivo ni contraseñas al repositorio.

## Contenido de este repositorio

| Archivo | Contenido |
| :--- | :--- |
| `gea-theme.zip` | Paquete del tema de WordPress. |
| `README.md` | Presentación y guía para arrancar. |
