# Stack tecnológico recomendado

## Frontend web

- React.
- Next.js.
- TypeScript.
- Tailwind CSS.

Uso:

- Administración.
- Reportes.
- Diseño visual de depósito.
- Consulta de stock.

## Mobile / tablet operativa

- PWA responsive.
- Posible empaquetado Android con Capacitor.

Debe soportar:

- Cámara para QR.
- Lector configurado como teclado.
- Dispositivos industriales Android.
- Futuro lector RFID.

## Backend

Recomendado:

- NestJS.
- TypeScript.

Alternativa futura para IA/OCR:

- FastAPI como microservicio específico.

## Base de datos

- PostgreSQL.

## Cache y colas

- Redis.
- BullMQ si se usa Node/NestJS.

## Archivos

- S3 compatible.
- MinIO para instalación privada/local.

## Mapas visuales

MVP:

- Mapa 2D.
- SVG o HTML/CSS grid.
- Evitar 3D.

## Impresión

Soportar varias estrategias:

- PDF/imagen descargable.
- Impresión desde navegador.
- Servicio local de impresión.
- Lenguaje específico de impresora en etapas futuras.

## Offline

MVP:

- Diseñar arquitectura compatible.
- Implementar offline parcial en etapa posterior.
