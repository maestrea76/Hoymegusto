# Hoy Me Gusto

Catálogo web de **[@hoymegusto](https://www.instagram.com/hoymegusto)** (Instagram), el proyecto de reseñas reales de belleza y cuidado de la piel con una pega honesta.

🌐 **Web: [https://maestre76.com/](https://maestre76.com/)**

## Qué es

Hoy Me Gusto nace en Instagram: vídeos cortos en los que Inés presenta un producto de belleza o cuidado personal contando lo que más se repite en las reseñas reales de quienes ya lo usan, siempre con una pega honesta.

Esta web es el catálogo que acompaña a esos vídeos: cada producto tiene su ficha con foto, el caption de Instagram y el enlace de compra en Amazon.

## Qué hay en la web

- **95 productos** de belleza, cuidado de la piel, cabello y maquillaje.
- **Buscador y filtros por categoría** para encontrar cada producto.
- **Foto, caption de Instagram y enlace de compra en Amazon** en cada ficha (enlace directo cuando está confirmado, o búsqueda en Amazon en caso contrario).
- **Lo último**: los productos de los vídeos más recientes.
- **Enlace al reel** de Instagram cuando el producto ya tiene vídeo publicado.

## Cómo funciona la web

Es una web estática, sin servidor ni base de datos, publicada con **GitHub Pages** desde este repositorio.

- `index.html` es el catálogo completo (también se sirve desde la raíz del dominio).
- `hoymegusto/index.html` es la misma página en la ruta `/hoymegusto/`, que se mantiene en vivo para que los enlaces ya publicados en Instagram sigan funcionando.
- `CNAME` define el dominio personalizado `maestre76.com`.

## Cómo se mantiene

Los datos de cada producto (nombre, marca, foto, caption de Instagram y enlace de compra) se preparan en los packs de cada vídeo y se vuelcan al catálogo, que se regenera y se publica.

### Añadir o actualizar un producto

1. Preparar la ficha del producto: nombre, marca, tamaño, foto (packshot), caption de Instagram y enlace de compra en Amazon.
2. Añadirla al catálogo y regenerar la web.
3. Publicar el cambio: al subirlo a la rama `main`, GitHub Pages lo sirve automáticamente en [maestre76.com](https://maestre76.com/).

## Enlaces

- Instagram: [@hoymegusto](https://www.instagram.com/hoymegusto)
- Web: [maestre76.com](https://maestre76.com/)

## Nota sobre los enlaces de compra

Los enlaces a Amazon son enlaces de afiliado: si compras a través de ellos, el proyecto puede recibir una pequeña comisión sin coste adicional para ti.
