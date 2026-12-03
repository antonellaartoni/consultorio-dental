# Esmalte · Presupuesto odontológico, plan mensual y turnos

Una web para consultorios odontológicos que atienden **particular**: el paciente elige lo que necesita, ve **cuánto sale y cómo pagarlo en cuotas**, puede sumarse a un **plan mensual** que reemplaza a la obra social, y **reserva su turno** con recordatorio del próximo control. Todo llega armado al WhatsApp del consultorio.

**Demo en vivo:** https://antonellaartoni.github.io/consultorio-dental/

> Esmalte es un consultorio ficticio y los precios son de ejemplo. Es una demo de [Anto Dev](https://www.instagram.com/antodevar_/) para mostrar cómo una web puede resolver un problema real de un rubro.

![Captura de la demo](captura.png)

## Por qué este nicho

Cada vez más gente se atiende el dentista **sin obra social**, y cada vez más consultorios atienden solo particular:

- **1.246.285 personas se quedaron sin obra social, prepaga ni mutual** entre fines de 2023 y el primer trimestre de 2026 (Instituto Argentina Grande, con datos del INDEC; publicado en septiembre de 2026).
- **Los odontólogos que atienden PAMI suspendieron la atención desde mayo de 2026** por falta de pago (APPAMIA), y la demanda pasó a hospitales con largas filas.
- Los aranceles de obras sociales quedaron atrasados frente a insumos que en su mayoría son importados, y muchos profesionales dejaron de atenderlas.

El paciente que ahora paga de su bolsillo quiere saber **cuánto sale antes de sentarse en el sillón**, y el consultorio necesita **ingresos previsibles** sin la obra social.

## El problema que resuelve

Hoy, en la mayoría de los consultorios chicos:

1. El paciente pregunta por WhatsApp "¿cuánto sale un arreglo?" y la respuesta es "hay que verte".
2. El presupuesto se da en el sillón, de palabra o en un papel, sin opciones de pago claras.
3. Los turnos se coordinan mensaje por mensaje, y el paciente no vuelve al control hasta que le duele algo.

## Qué mejora

| Antes | Con Esmalte |
|---|---|
| "¿Cuánto sale?" → "hay que verte" | Precio de referencia por tratamiento, a la vista |
| El total asusta y el paciente posterga | Contado con descuento, 3 cuotas sin interés o 6 cuotas, con el valor de cada cuota |
| Sin obra social, sin ingresos fijos | Plan mensual: controles y limpieza incluidos, 15 % off y urgencias en 24 h |
| Turnos coordinados por mensaje | Horarios libres de los próximos días y reserva en un toque |
| El paciente vuelve solo cuando le duele | Recordatorio del próximo control a los 6 meses |

## Funcionalidades

- **Presupuesto armado por el paciente:** tratamientos con precio, cantidad de piezas y total al instante.
- **Formas de pago:** contado con 10 % off, 3 cuotas sin interés o 6 cuotas con recargo, con el valor de la cuota.
- **Plan mensual (membresía):** muestra cuánto ahorra el paciente en ese tratamiento si se suma.
- **Turnos:** próximos días hábiles, horarios ocupados y libres.
- **Recordatorio del próximo control** con la fecha calculada.
- **Pedido por WhatsApp** con tratamiento, forma de pago, total y turno ya escritos.

En una versión real, los precios, horarios y el plan se cargan desde un panel, los turnos se sincronizan con la agenda del consultorio, el cobro se hace con Mercado Pago y los recordatorios salen solos por WhatsApp.

## Tecnología

HTML, CSS y JavaScript, sin dependencias. Un solo archivo (`index.html`), pensado para verse bien en el celu.

```bash
npm start   # sirve la demo en http://localhost:8784
```

---

Hecho por [Anto Dev](https://www.instagram.com/antodevar_/) · desarrollo web y sistemas a medida.
