# Mis finanzas

App web para llevar tus finanzas personales y planear inversiones, en pesos mexicanos.

**Ábrela aquí:** https://finanzas.reborujo.mx

## Pestañas
- **Inicio**: cómo vas este mes, ingresos contra gastos de los últimos 6 meses, tu siguiente paso y el respaldo de tus datos.
- **Registro**: tus ingresos (sueldo y otros) y gastos por categoría, incluidos los gastos hormiga.
- **Deudas**: inventario de tarjetas, préstamos y créditos con un plan avalancha o bola de nieve, y tus gastos fijos y compromisos (casa, auto, inscripciones, suscripciones).
- **Fondo**: fondo de emergencia de 6 meses de gastos, con avance y proyección.
- **Inversión**: simulador con interés compuesto, opciones BBVA México y CETES, metas de ahorro y glosario.

Todas las pestañas usan los mismos datos. Tus ingresos y gastos registrados alimentan la meta del fondo y el simulador.

## Tus datos
Se guardan solo en el dispositivo donde los capturas. Este repositorio contiene únicamente la app, nunca tus datos. Para no perderlos y para pasarlos a otro equipo, usa **Exportar respaldo** e **Importar respaldo** en Inicio.

## Cómo editarla
Todo está en `index.html` (HTML, CSS y JavaScript), sin dependencias.

```powershell
git clone https://github.com/Hove0710/simulador-inversion.git
```

Haz tus cambios, luego `git add`, `git commit` y `git push`. La página se actualiza en uno o dos minutos.

> Es una herramienta educativa y no es asesoría financiera. Las tasas de inversión son aproximadas: revísalas en la app de BBVA y en cetesdirecto.com.
