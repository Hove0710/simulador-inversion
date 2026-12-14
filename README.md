# Simulador de inversión

Una página web que te ayuda a decidir cuánto invertir y cómo repartirlo. Usa interés compuesto y compara opciones de BBVA México (pagaré, fondos de deuda, BBVA Invest, renta variable) con CETES.

**Ábrela aquí:** https://finanzas.reborujo.mx (antes: https://hove0710.github.io/simulador-inversion/)

## Qué incluye
- Cuánto invertir: el fondo de emergencia va primero, luego el capital inicial y la aportación mensual.
- Una mezcla sugerida para cada perfil: conservador, moderado o agresivo.
- La proyección año por año, con ISR e inflación.
- Metas de ahorro. Para cada una calcula la aportación mensual y te dice dónde guardar el dinero según el plazo.
- Un glosario de términos.

## Cómo editarla
Todo está en un solo archivo, `index.html` (HTML, CSS y JavaScript), y no hay que instalar nada. Las tasas de referencia están en el arreglo `P`, dentro del `<script>`.

```powershell
git clone https://github.com/Hove0710/simulador-inversion.git
```

Ábrelo en el navegador, haz tus cambios y luego `git add`, `git commit` y `git push`. GitHub Pages se actualiza en uno o dos minutos.

> Es una herramienta educativa y no es asesoría financiera. Las tasas son aproximadas: revísalas en la app de BBVA y en cetesdirecto.com.
