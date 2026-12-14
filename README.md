# ConnectaTel | Llamadas y mensajes en México y Colombia

Este proyecto analiza cómo usan el servicio móvil 4,000 clientes de ConnectaTel. Compara la frecuencia de llamadas y mensajes y los minutos de voz por plan, edad y país. El objetivo es identificar consumos atípicos y decidir qué ofertas conviene probar con cada segmento.

[Ver el análisis completo con sus gráficas](./S7%20Version-Estudiante-Project-ConnectaTel.ipynb) · [Abrir en Google Colab](https://colab.research.google.com/github/Axel-JP/connectatel-analisis/blob/main/S7%20Version-Estudiante-Project-ConnectaTel.ipynb)

## Hallazgos principales

- **Básico y Premium tuvieron la misma mediana de uso** durante el semestre, con 4 llamadas y 5 mensajes por cliente. La mediana de voz fue de 19.51 minutos en Básico y de 20.30 en Premium.
- **El grupo de uso medio concentró el 78.3 % de los minutos.** Sus 2,941 clientes representan el 73.5 % del total. Es el grupo con mayor alcance para probar una acción de retención.
- **Solo 9 de los 12,594 meses con actividad registrados por clientes de Básico superaron el cupo de voz.** Antes de proponer un cambio de plan conviene revisar también el consumo de datos móviles y la facturación.

## Fuentes de datos

Los enlaces permiten descargar los tres archivos originales del proyecto. Cada fila de actividad representa una llamada o un mensaje.

| Archivo | Filas | Información |
| --- | ---: | --- |
| [plans.csv](https://drive.google.com/uc?export=download&id=17Mkcs9rRWwiC_gaqVBYuFieON7s9v7Bn) | 2 | Cuota mensual, minutos, mensajes y GB incluidos, y cargos por excedentes. |
| [users_latam.csv](https://drive.google.com/uc?export=download&id=17wuqxalUsUnw9PXvCN2_UaAz6xeS9B0T) | 4,000 | Identificador del cliente, edad, ciudad, plan y fechas de alta y baja. |
| [usage.csv](https://drive.google.com/uc?export=download&id=11T8MQf-ouxJu9tia4F8aNpY7M_fb9O4h) | 40,000 | Identificador del cliente, fecha, tipo de evento, duración de llamada y longitud de mensaje. |

El periodo observado va del **1 de enero al 30 de junio de 2024**. Se excluyen del acumulado los 50 eventos sin fecha. Los perfiles incluyen a todos los clientes, incluso a quienes carecen de actividad fechada.

## Etapas del análisis

1. **Exploración y calidad de datos.** Se revisan dimensiones, tipos, identificadores duplicados, valores faltantes, códigos inválidos y fechas fuera del periodo.
2. **Limpieza.** Se sustituyen 55 edades inválidas por la mediana de 48 años. El país se infiere de la ciudad. Los 565 clientes cuya ubicación se desconoce quedan en un grupo propio.
3. **Perfil por cliente.** Se suman llamadas, mensajes y minutos por `user_id`. La tabla resultante se une a los clientes y al catálogo de planes. Los cupos se comparan con el consumo de cada mes activo.
4. **Distribuciones y valores atípicos.** Se comparan porcentajes dentro de cada plan mediante histogramas. Los diagramas de caja y la regla de 1.5 veces el rango intercuartílico permiten identificar qué clientes conviene revisar.
5. **Segmentación y recomendaciones.** Se comparan los grupos de edad, país y frecuencia de uso. El informe ejecutivo propone acciones comerciales y señala las fechas que requieren verificación.

## Cómo ejecutar el notebook

### Google Colab

1. Descarga los tres archivos CSV de la tabla anterior.
2. Abre [el notebook en Google Colab](https://colab.research.google.com/github/Axel-JP/connectatel-analisis/blob/main/S7%20Version-Estudiante-Project-ConnectaTel.ipynb). Para conservar tus cambios, guarda una copia en tu Drive.
3. En el panel **Archivos**, crea la carpeta `data` dentro de `/content`. Sube allí los tres CSV con sus nombres originales.
4. Elige **Entorno de ejecución → Ejecutar todas**. Cada sesión nueva necesita acceso a los tres CSV.

### JupyterLab local

Guarda los CSV en una carpeta `data` junto al notebook. Desde la carpeta del proyecto, usa Python 3.12 y las versiones de las bibliotecas con las que se verificó el análisis.

```bash
python -m pip install jupyterlab ipykernel pandas==2.2.3 numpy==2.3.5 seaborn==0.13.2 matplotlib==3.10.8
python -m jupyterlab
```

Abre el notebook y selecciona **Run → Run All Cells**. En TripleTen, el código también busca los archivos en `/datasets/`.

## Cómo verificar la reproducción

Ejecuta las celdas desde el inicio en una sesión limpia. El paso 4.1 crea `user_profile`, que se usa en las gráficas y la segmentación. Compara las salidas con estos resultados de referencia.

| Paso | Resultado esperado |
| --- | --- |
| 4.1 · Perfil de clientes | 4,000 clientes únicos y 39,950 eventos con fecha. |
| 4.1 · Consumo acumulado | 22,068 mensajes, 17,882 llamadas y 91,212.18 minutos de voz. |
| 5.2 · Valores atípicos | 157 clientes distintos con al menos una métrica fuera de los límites. |
| 6 · Frecuencia de uso | 781 clientes de bajo uso, 2,941 de uso medio y 278 de alto uso. |

**Límite de interpretación.** Hay 10,098 eventos fechados que aparecen antes del alta o después de la baja interpretada. Se conservaron como tráfico registrado. Conviene conciliar esas fechas antes de elegir a los destinatarios de una campaña.
