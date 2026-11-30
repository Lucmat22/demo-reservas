# Demo Reservas — Reserva de asientos para eventos

Demo autocontenida de un sistema de reserva de asientos para un evento: el visitante elige sus asientos en un mapa interactivo, deja sus datos, envía el comprobante de pago por WhatsApp y la reserva queda registrada. Incluye un panel de administración sencillo para gestionar las reservas.

> ⚠️ Es una **demo con datos de ejemplo**: el evento, los precios, el número de WhatsApp, los datos bancarios y la contraseña de administración del archivo son valores ficticios/de muestra, visibles a propósito en el bloque `CONFIG` de `index.html`. No es un sistema en producción.

## El problema

Vender entradas de un evento pequeño (teatro, concierto, conferencia) suele hacerse con mensajes sueltos y listas en papel: se duplican asientos y nadie sabe qué está vendido. Esta demo muestra el flujo completo —mapa de asientos, reserva y confirmación— en un solo archivo que cualquiera puede abrir.

## Funcionalidad

- Mapa de asientos configurable (filas × columnas) con estados: libre, seleccionado, ocupado.
- Flujo de reserva con datos del comprador y envío del comprobante por WhatsApp.
- Panel de administración (protegido por la contraseña demo del `CONFIG`) para ver y gestionar reservas.
- Persistencia en el navegador con `localStorage` (clave `demo_reservas_v1`): sin servidor ni base de datos.
- Todo el negocio (título, fecha, lugar, precio, colores de marca, datos bancarios) se configura editando el bloque `CONFIG` al inicio del script.

## Stack

HTML + CSS + JavaScript vanilla, en **un solo archivo** (`index.html`). Sin dependencias ni build. (Usa Tailwind por CDN para los estilos.)

## Cómo correrlo

```bash
# Opción 1: abrir index.html directamente en el navegador
# Opción 2: servirlo con cualquier servidor estático
python3 -m http.server 8000
# Abrir http://localhost:8000
```

## Estructura

```
demo-reservas/
├── index.html              # Toda la aplicación (UI + lógica + datos demo)
├── AGENTS.md               # Notas internas del proyecto
└── docs/harness/PROJECT.md # Ficha del subproyecto
```

## Autor

Lucas Matías Guanin Chusin — **Lucmatek** (Quito, Ecuador) · https://lucmatek.com

## Licencia

MIT — ver [LICENSE](LICENSE).
