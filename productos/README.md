# Pack del estudiante (para vender en Etsy u otro marketplace)

Carpeta `pack-estudiantes/`:

| Archivo | Qué es |
|---|---|
| `01_Planificador_Estudio_Semanal.xlsx` | Horario por horas con desplegables, colores automáticos y contador de horas por asignatura |
| `02_Registro_Notas_Bachillerato.xlsx` | Notas por evaluación (1.º y 2.º), nota final, qué necesitas en la 3.ª y nota media de Bachillerato |
| `03_Calculadora_Nota_Acceso_PAU.xlsx` | Calificación de acceso, nota de admisión (hasta 14), nota de corte y nota necesaria |
| `04_Horario_y_Planes_Imprimible.pdf` | 4 páginas A4: horario de clases, planificador semanal, calendario de exámenes y objetivos |
| `imagenes/` | Portadas y láminas «qué incluye» (2000×1500) para los anuncios |
| `anuncios/` | Título, etiquetas, descripción y precio de cada anuncio + respuestas tipo a compradores |

La web de la idea B está en `../web-calculadora/index.html` (un solo archivo, se abre en el navegador).

## Qué está comprobado y qué no

**Comprobado**
- Las fórmulas de los 3 Excel se recalcularon con LibreOffice: 0 errores. Los resultados del ejemplo coinciden con mis cálculos a mano
  (por ejemplo: calificación de acceso 7,960, nota de admisión 11,110, nota media de Bachillerato 6,85).
- La web da exactamente los mismos resultados que el Excel con los mismos datos, y se probó en un navegador con casos límite.
- El PDF tiene 4 páginas A4 horizontales.

**NO comprobado: hay que revisarlo antes de vender**
1. **No se han abierto en Microsoft Excel real.** Solo en LibreOffice. Abrid los 3 archivos en Excel y comprobad que los desplegables, los colores y las fórmulas funcionan.
2. **Google Sheets y Numbers:** sin probar. No lo anunciéis hasta probarlo.
3. **Las normas de la PAU** (60 % Bachillerato + 40 % fase de acceso, mínimos de 4 y 5, ponderaciones 0 / 0,1 / 0,2 y máximo de 14) las he puesto de mi conocimiento general
   y **no las he cotejado con la normativa oficial vigente en Andalucía**. Comprobadlas (Distrito Único Andaluz / vuestra universidad) y corregid el bloque «Parámetros» si hiciera falta.
   Por eso el archivo y los anuncios dicen que es orientativo y no oficial.
4. **Límites de Etsy** (título 140 caracteres, 13 etiquetas de 20): no los pude confirmar en una fuente oficial; están respetados, pero comprobadlos al publicar.
5. **Declaración de uso de IA en Etsy:** las plantillas y los textos se han hecho con ayuda de IA. Etsy tiene normas sobre declararlo y las fuentes que encontré no coinciden en cómo.
   Leed la política vigente en el editor de Etsy y ajustad la frase del apartado «Transparencia» de cada anuncio.

## Antes de nada: lo legal
Leed `../LEGAL.md`. **No publiquéis ni cobréis hasta haber hablado con un gestor o el CADE.** Con ventas de 30–40 €/mes, una cuota de autónomo (desde 80 €/mes) se come todo el beneficio.

## Cómo publicarlo (lo hace un adulto de la familia, titular de la cuenta)
1. Un padre, madre o tutor abre la cuenta de vendedor a su nombre (Etsy no admite menores como titulares; el menor puede ayudar, pero la cuenta, el cobro y los impuestos son del adulto).
2. Consultad con un gestor las obligaciones fiscales de los ingresos antes de empezar a cobrar.
3. Para cada anuncio de `anuncios/`: subir imágenes en el orden indicado, pegar título y descripción, añadir las 13 etiquetas, elegir «descarga digital» y subir el archivo.
4. Precios sugeridos: 3,99 € · 3,99 € · 4,99 € · pack 9,99 €. Etsy cobra comisiones (publicación, venta y pago); mirad las tarifas actuales para calcular cuánto os queda.
5. Probad la compra de vuestro propio anuncio (o descargad el archivo tal como lo ve el comprador) para confirmar que el archivo correcto llega.

## Expectativas realistas
- Con precios de 4–10 €, cada venta deja poco después de comisiones: 10 ventas al mes serían unos 30–40 € brutos.
- Etsy tiene mucha competencia en plantillas de estudio. Lo normal es que las primeras ventas tarden semanas, y puede que no lleguen.
- Lo que más ayuda: más imágenes por anuncio (Etsy admite hasta 10), buenas etiquetas y esperar. Puedo preparar más imágenes si queréis.
