# Mapa de análisis: Creativa Gráficas (web)

Alcance: tienda online de productos personalizables (textil, gorras, tazas, merchandising) con personalizador "sube tu diseño y míralo sobre el producto", precios por volumen, carrito y pago.
Para: web propia del usuario, con su propio catálogo y marca ("con otras cosas").
Fecha: 2026-12-02

> Solo fuentes públicas, leídas a ritmo humano (unas 8 páginas). No se copió código, textos ni imágenes del sitio; las capturas de `replica/screens/` son solo referencia y **no van en la web nueva**.

## Fuentes

| # | fuente | URL | notas |
| --- | --- | --- | --- |
| 1 | inicio | https://creativagraficas.com/ | estructura de la home, secciones, menú, pie |
| 2 | tienda / catálogo | https://creativagraficas.com/tienda/ | listado, árbol de categorías, filtro por marca |
| 3 | ficha de producto | https://creativagraficas.com/producto/camiseta-unisex-stanley-stella-asher-sttu078/ | modo "Comprar liso" y "Personalizar con tu diseño" |
| 4 | personalizador | https://creativagraficas.com/personalizador/ | entrada al flujo de personalización por tipo de producto |
| 5 | carrito | https://creativagraficas.com/carrito/ | estado vacío; `/finalizar-compra/` redirige aquí si está vacío |
| 6 | mi cuenta | https://creativagraficas.com/mi-cuenta/ | formulario de acceso (usuario, contraseña, recordarme) |
| 7 | preguntas frecuentes | https://creativagraficas.com/preguntas-frecuentes/ | servicios, presupuesto, plazos, envíos |
| 8 | metadatos del sitio | HTML de la home | WordPress 7.1 + WooCommerce 11.3; pagos con Stripe |

No se encontró: API pública, app móvil, changelog ni página de precios aparte (los precios están en cada producto).

## Ciclo principal (lo que se paga)

El cliente elige un producto base (camiseta, gorra, taza…), sube su diseño en PNG, lo ve sobre el producto, elige posición de impresión, color, cantidad (precio por volumen) y reparto de tallas, y paga online. Alternativa: comprar el producto "liso" sin imprimir, o pedir presupuesto por WhatsApp (banners, rotulación).

## Plataforma detectada

- WordPress + WooCommerce (generador en el HTML).
- Personalizador y selectores de color/talla propios (botones `cgsw`), no son de WooCommerce estándar.
- Pago: "Pago seguro con Stripe".
- Extras: barra superior "Envíos GRATIS a partir de 300 €", ruleta de descuentos con captura de email, botón flotante de WhatsApp, widget de reseñas de Google (Trustindex), carrito lateral (drawer).

## Pantallas

| ID | pantalla | ruta | propósito | componentes clave | estados vistos |
| --- | --- | --- | --- | --- | --- |
| S01 | Inicio | `/` | vender la idea "Hazlo tuyo" y llevar al personalizador o catálogo | hero con 2 CTA, carrusel "Más vendidos", bloque de marca destacada, banner "Pedir presupuesto" (WhatsApp), carrusel por categoría, "¿Qué quieres personalizar?" (camisetas/tazas/gorras), grid "Para personalizar", 3 ventajas, reseñas, CTA final | lleno, móvil |
| S02 | Menú de categorías | cabecera, "Categorías" | navegar el árbol (≈10 categorías raíz, 2–3 niveles) | mega-menú/panel lateral con buscador por categoría | abierto/cerrado, móvil |
| S03 | Tienda / listado | `/tienda/`, `/categoria-producto/{slug}/`, `?filter_marca=` | ver catálogo | breadcrumb, filtro por marca, tarjetas (marca, nombre, nº colores, precio o rango, "+ impresión", botón Ver/Personalizar), paginación | lleno, móvil |
| S04 | Búsqueda | `/?s=…&post_type=product` | buscar productos | modal de búsqueda en cabecera, resultados como S03 | inferido |
| S05 | Ficha – Comprar liso | `/producto/{slug}/` | comprar el producto sin imprimir | galería, badge "Personalizable", nombre, referencia, rango de precio, pestañas Comprar liso / Personalizar, swatches de color, botones de talla, cantidad, "Añadir al carrito", Stripe + WhatsApp, descripción, tabla Características (color, talla, marca, composición, género, tipo, modelo, uds. por pack/caja), valoraciones, relacionados | lleno, móvil |
| S05b | Ficha – Personalizar | `/producto/{slug}/#personalizar` | personalizar y comprar | ver detalle abajo | vacío (sin diseño), móvil |
| S06 | Personalizador (hub) | `/personalizador/` | elegir qué personalizar | banner "Ahorra 20% comprando por mayor", tarjetas por tipo con nº de modelos (Camisetas 242, Gorras 8, Tazas 32), grid de modelos con "+ impresión" | lleno, móvil |
| S07 | Carrito lateral | icono de carrito | resumen rápido | drawer: líneas, "Pagos seguros", "Envíos a toda España", "Paquete asegurado", Continuar comprando / ir al carrito | vacío |
| S08 | Carrito | `/carrito/` | revisar el pedido | lista de líneas, totales, ir a pagar | vacío ("Tu carrito está vacío" + Volver a la tienda); lleno **no visto** |
| S09 | Finalizar compra | `/finalizar-compra/` | datos y pago | **no visto** (redirige al carrito si está vacío). Inferido: facturación/envío de WooCommerce + Stripe | — |
| S10 | Mi cuenta | `/mi-cuenta/` | acceso del cliente | formulario: usuario/email, contraseña, recordarme; **no se vio registro**. Inferido: pedidos, direcciones, datos de cuenta | sin sesión |
| S11 | Preguntas frecuentes | `/preguntas-frecuentes/` | resolver dudas | acordeón de 12 preguntas | lleno |
| S12 | Páginas institucionales | `/sobre-nosotros/`, `/creativa-lured/`, `#contacto` | marca, línea propia, contacto | texto + contacto (dirección, email, WhatsApp) | no revisadas a fondo |
| S13 | Legales | `/aviso-legal/`, `/politica-privacidad/`, `/politica-cookies/`, `/politica-de-accesibilidad/` | cumplimiento | texto | no revisadas |
| S14 | Ruleta de descuento (modal) | aparece al navegar + botón flotante "¡Gira y gana!" | captar emails | ruleta (5%, 10%, 15%, 20%, 5 €, envío gratis, "sigue jugando"), nombre opcional, email, 2 casillas (privacidad, ofertas/carrito abandonado), "Girar la ruleta" | abierto |

### Detalle de S05b (el corazón del sitio)

1. **Lienzo** a la izquierda: pestañas por cara (Frente / Espalda, cada una con estado "Falta diseño"), cuadrícula con reglas en cm y "Área de impresión 19 × 27 cm".
2. **Subir diseño**: PNG con fondo transparente, hasta 25 MB, arrastrar o elegir archivo. Controles: Tamaño (deslizador), Ajustar, Llenar, Centrar, Cambiar imagen, botón "Ver cómo queda" (vista previa sobre el producto).
3. **¿Dónde imprimimos?** Tarjetas con miniatura, medida y "impresión desde X € / ud": Frente y espalda (2 diseños 19×27 cm, desde 3,00 €), Frente centro (20×8 cm, desde 3,00 €), Pecho izquierdo (8×5 cm, desde 1,20 €).
4. **Color** con swatches (cambia el color del lienzo).
5. **¿Cuántas unidades?** Tramos de precio de impresión: 1 ud 7,00 €, 10 uds 7,00 €, 50 uds 5,00 € (−29 %), 100 uds 3,50 € (−50 %), "Ver más cantidades".
6. **Reparte las tallas**: una casilla numérica por talla con contador "0 / N".
7. **Resumen** (caja oscura): total, "N unidad(es) · producto X € + impresión Y € por unidad", lista de lo que falta ("sube el diseño de frente, sube el de espalda, reparte 1 unidad más entre las tallas"), botón "Añadir al carrito" desactivado hasta completar.

## Flujos

```
F01 Personalizar y comprar (ciclo principal)
    S01 -> S06 (o S03) -> S05b -> elegir posición -> subir PNG -> ajustar -> color
        -> cantidad -> repartir tallas -> Añadir al carrito -> S07 -> S08 -> S09 -> pago Stripe
    clics del camino feliz: ~12 (contando subir archivo y 1 talla)
    casos límite: PNG con fondo, archivo > 25 MB, diseño fuera del área, falta una cara en
        "frente y espalda", tallas que no suman la cantidad, cantidad entre tramos,
        color sin stock, sesión caducada con archivos subidos
F02 Comprar liso
    S03 -> S05 -> color -> talla -> cantidad -> Añadir al carrito -> S08 -> S09
    clics: ~6
    casos límite: variante sin stock, combinación color/talla inexistente
F03 Pedir presupuesto (banners, rotulación, impresión directa)
    S01 "Pedir presupuesto" -> WhatsApp con mensaje prellenado
    clics: 1
F04 Buscar / filtrar
    cabecera -> S04, o S02 categoría -> S03 -> filtro de marca
F05 Captar email con la ruleta
    S14 -> nombre, email, aceptar privacidad -> girar -> cupón
    casos límite: email repetido, sin aceptar la privacidad, cupón ya usado
F06 Cliente vuelve
    S10 acceder -> pedidos / repetir pedido (FAQ: "conservamos referencias…")
```

## Componentes

| componente | variantes | estados | usado en |
| --- | --- | --- | --- |
| Barra de aviso superior | texto promo | — | todas |
| Cabecera | transparente sobre hero / sólida | menú abierto, carrito con contador | todas |
| Mega-menú de categorías | escritorio, panel móvil | abierto, con buscador interno | todas |
| Hero de página | foto de fondo + título | — | S01, S05, páginas |
| Tarjeta de producto | liso ("Ver") / personalizable ("+ impresión", "Personalizar") | hover, rango de precio | S01, S03, S06 |
| Carrusel de productos | — | flechas | S01 |
| Breadcrumb | — | — | S03, S05 |
| Badge | "Personalizable", descuento "−29 %" | — | S05, S05b |
| Pestañas segmentadas | Comprar liso / Personalizar | activa | S05 |
| Swatch de color | círculo | seleccionado, sin stock | S05, S05b |
| Botón de talla | texto | seleccionado, sin stock | S05 |
| Tarjeta de opción (radio) | posición de impresión, tramo de cantidad | seleccionada | S05b |
| Lienzo de diseño | por cara, con reglas en cm | vacío, con diseño, fuera de área | S05b |
| Zona de subida | arrastrar / elegir | vacía, subiendo, error, con archivo | S05b |
| Deslizador | tamaño | — | S05b |
| Rejilla de tallas con número | — | contador N / total | S05b |
| Caja resumen de precio | — | incompleto (botón desactivado), listo | S05b |
| Tabla de características | clave / valor | — | S05 |
| Acordeón | — | abierto/cerrado | S11 |
| Carrito lateral (drawer) | — | vacío, con líneas | todas |
| Modal | ruleta, búsqueda | abierto | S14, S04 |
| Botón flotante | WhatsApp, "¡Gira y gana!", carrito | — | todas |
| Bloque de reseñas | widget de Google | — | S01 |
| Botón | primario, secundario, enlace en mayúsculas | normal, hover, desactivado | todas |

## Modelo de datos inferido

```
Category     id, parent_id, name, slug, sort
             evidencia: S02 (≈10 raíces, 2–3 niveles), URLs /categoria-producto/a/b/c/
             confianza: alta
Brand        id, name, slug
             evidencia: ?filter_marca=stamina, stanley-stella…   confianza: alta
Product      id, name, slug, sku ("Ref."), brand_id, description, specs (composición,
             género, tipo, modelo, uds_pack, uds_caja), is_customizable, base_price_min/max,
             images[]
             evidencia: S05, tabla de características   confianza: alta
ProductCategory  product_id, category_id (n-n: un producto está en varias)   confianza: alta
Variant      id, product_id, color, color_hex, size, price, stock, images[]
             evidencia: S05 swatches + tallas, rango de precio   confianza: alta (stock: suposición)
PrintPlacement  id, product_type, name (frente y espalda | frente centro | pecho izquierdo…),
             faces[] (frente, espalda), area_w_cm, area_h_cm, base_price
             evidencia: S05b "¿Dónde imprimimos?"   confianza: media
PrintPriceTier  placement_id | method_id, min_qty, unit_price
             evidencia: S05b tramos 1/10/50/100   confianza: media
PrintMethod  id, name (vinilo, serigrafía, bordado, sublimación, impresión directa), size (S/M/L), position
             evidencia: S03 lista "Vinilo – Pecho Pequeño", "Serigrafía Frontal", "Bordado Espalda",
             "Sublimation – Front Large" como productos-servicio   confianza: media (parecen productos
             auxiliares de WooCommerce que se suman a la línea)
Design       id, session_or_user_id, file_url (PNG), width_px, height_px, transform (escala, x, y)
             evidencia: S05b subir/ajustar/centrar   confianza: media
Cart / CartLine  line: variant_id, mode (liso | personalizado), placement_id, designs[] por cara,
             size_breakdown {talla: cantidad}, qty, unit_product_price, unit_print_price
             evidencia: resumen de S05b   confianza: media
Order        id, number, customer_id|guest, status, lines, subtotal, shipping, discount,
             total, stripe_payment_id, billing, shipping_address
             evidencia: WooCommerce + Stripe, envío gratis desde 300 €   confianza: media (no visto)
Customer     id, email, password, name, addresses
             evidencia: S10   confianza: alta
Coupon       code, type (%, €, envío gratis), value, single_use
             evidencia: S14 premios de la ruleta   confianza: media
Lead         name, email, consent_privacy, consent_marketing, prize, created_at
             evidencia: S14   confianza: alta
Review       product_id, rating, author, email, comment
             evidencia: formulario de valoraciones en S05   confianza: alta
```

Relaciones: Category 1-n Category (árbol), Product n-n Category, Brand 1-n Product, Product 1-n Variant, Product (tipo) 1-n PrintPlacement 1-n PrintPriceTier, CartLine 1-n Design (una por cara), Order 1-n OrderLine, Customer 1-n Order, Lead → Coupon.

## Matriz de funciones

Ver `features.csv`. Must: 20, should: 15, could: 9, skip: 4.

## Fuera de alcance (no se puede o no se debe copiar)

- El catálogo de proveedores (fotos, fichas y textos de Stamina, Stanley/Stella, Fruit of the Loom…): vienen de los feeds de esos mayoristas. Tu web necesita tus propios acuerdos con proveedores y sus feeds.
- Textos, logotipo, fotos, nombre y la marca "Creativa Lured" del sitio.
- Sus reseñas de Google y sus datos de clientes.
- Su taller (producción, rotulación e instalación local).

## Oportunidades vistas (para replica-entrepreneur)

- La ficha de la camiseta Asher muestra la descripción de una **bolsa tote**: las descripciones están mal asignadas.
- Los servicios de impresión aparecen como productos en el catálogo ("Vinilo – Pecho Pequeño", "Royalty derechos de autor"), lo que ensucia la tienda.
- La "impresión directa" obliga a llamar por teléfono antes de comprar.
- Menú de categorías repetido en cada página: HTML pesado.

## Tamaño

Pantallas 14, flujos 6, entidades 14.
Partes difíciles: (1) el personalizador con lienzo por cara, escala en cm y vista previa sobre el producto; (2) el precio combinado producto + impresión por tramos y el reparto de tallas en una sola línea de carrito; (3) importar y mantener un catálogo grande con variantes desde los feeds de proveedores.
Tamaño: **M** (unas semanas) si se monta sobre WooCommerce o Shopify con un personalizador propio; **L** (un trimestre) si se hace todo a medida.
