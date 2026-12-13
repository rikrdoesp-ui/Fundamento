# Fundamento

App para auditorías ambientales y de seguridad y salud ocupacional en obras de Panamá. A cada hallazgo le asocia la norma, el artículo y el texto literal que incumple, y genera el informe.

**Abrir la app:** https://rikrdoesp-ui.github.io/Fundamento/

Las citas del catálogo están en estado "Propuesta": coteja cada una con la norma oficial antes de usarla en un informe.

## Datos

En la web, las auditorías y las fotos se guardan solo en el navegador donde se crean. No se envían a ningún servidor ni pasan de un equipo a otro. Exporta un respaldo con frecuencia desde "Respaldo e importación": borrar los datos del navegador borra las auditorías.

Si la app se abre como Artifact dentro de claude.ai, los datos se guardan en la cuenta de quien la usa, y "Sugerir con Claude" envía a Claude la descripción y hasta tres fotos del hallazgo.

## Desarrollo

Toda la app está en `index.html`, sin dependencias de código ni compilación. Solo carga las fuentes de Google Fonts. Pruebas:

```
node --test normativa.test.mjs
```
