# tallerflow-demo

# De llamada perdida a WhatsApp

Prototipo para instaladores de aire acondicionado. Cuando un instalador no puede atender una llamada, el sistema inicia una conversación por WhatsApp para recoger qué necesita el cliente, en qué zona está y qué franja le viene bien. El instalador recibe la solicitud y puede confirmar la cita desde el panel.

**Estado:** simulador local funcional. El modo `DRY_RUN` está activado por defecto: registra los mensajes que se enviarían, pero no contacta con nadie. El envío real y la validación de firmas de los webhooks están pendientes. No está listo para producción.

## Qué se puede probar

- **Flujo de cita:** simular una llamada perdida, responder como cliente y confirmar la solicitud desde el panel.
- **Casos especiales:** una llamada repetida no vuelve a generar un mensaje dentro de la ventana configurada; una llamada desde un fijo avisa al instalador; un número oculto solo se registra.
- **Varios negocios:** cada evento se asigna a su negocio según el número virtual de Zadarma o el identificador de WhatsApp de Meta. Los datos de prueba incluyen dos negocios.
- **Control del cliente:** la conversación permite pedir atención humana o darse de baja.

## Decisiones técnicas

- La conversación se modela como una **máquina de estados**, separada de las integraciones con Zadarma y Meta. Así se puede probar el flujo sin depender de esos servicios.
- Los webhooks responden rápido y el trabajo se procesa en segundo plano.
- SQLite guarda las conversaciones, solicitudes y eventos. El modo de simulación permite inspeccionar qué habría salido por WhatsApp.

**Stack:** Node.js 20+, TypeScript, Fastify, SQLite (better-sqlite3), Zod, Pino y Vitest.

## Probarlo en local

```bash
npm install
cp .env.example .env
npm run generar-clave
```

Copia el resultado en `ENCRYPTION_KEY` dentro de `.env` y mantén `DRY_RUN=true`.

```bash
npm run seed
npm run dev
```

En otra terminal, comprueba el estado del servidor y abre el simulador:

```bash
curl http://localhost:3000/salud
npm run chat -- --de +34612345678
```

El chat simula la llamada perdida y te deja responder con texto libre o elegir opciones. Para revisar y confirmar una cita solicitada, abre [el panel local](http://localhost:3000/admin) e inicia sesión con `ADMIN_USER` y `ADMIN_PASSWORD` de tu `.env`.

## Documentación y próximos pasos

- [Diagrama de la conversación](docs/estados.md)
- [Plantillas de WhatsApp](docs/plantillas.md)

Pendiente: validar las firmas de los webhooks, habilitar el envío real, añadir Docker y documentar el alta de nuevos negocios.