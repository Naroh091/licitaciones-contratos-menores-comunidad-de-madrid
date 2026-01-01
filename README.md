# licitaciones-contratos-menores-comunidad-de-madrid

Este repositorio contiene los datos scrapeados del [Portal de Contratación Pública de la Comunidad de Madrid](https://contratos-publicos.comunidad.madrid/), exportados en tramos de 15 días. Incluye licitaciones, contratos menores y otros procedimientos de contratación como los negociados sin publicidad.

## Por qué existe este repositorio

Mientras que en el Ministerio de Hacienda es posible descargar un archivo .zip con todos los contratos menores de toda la AGE (y otros organismos adscritos al portal), la Comunidad de Madrid obliga a pasar por su web, rellenar un captcha, y limita cada exportación a 50.000 resultados.

Esto es un diseño técnico deliberado para complicar el análisis de los contratos de forma sencilla. Poner palos en las ruedas para que bajarse los 4 millones de contratos menores sea tan costoso que desincentive hacerlo.

Además, el archivo que la Comunidad de Madrid permite exportar no sigue el estándar CODICE ("Componentes y Documentos Interoperables para la Contratación Electrónica"), modificando los campos y valores de forma que es más difícil normalizar los datos.
