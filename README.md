# SignaPDF

Aplicación web para colocar firmas manuscritas en documentos PDF directamente desde el navegador.

SignaPDF permite cargar un PDF, procesar una imagen de firma, ajustar su tamaño y orientación, colocarla en una o varias páginas y descargar una copia firmada. Los documentos y las imágenes permanecen en el equipo del usuario: no se envían a ningún servidor.

## Funcionalidades

- Carga de documentos PDF mediante selector de archivos o arrastrar y soltar.
- Límite indicado por la interfaz: 100 MB por PDF.
- Navegación entre páginas y ajuste del zoom.
- Carga de firmas PNG, JPG o JPEG.
- Eliminación automática del fondo claro de la firma con sensibilidad ajustable.
- Inserción de una firma en varias posiciones y páginas.
- Movimiento, cambio de tamaño, rotación y eliminación de firmas.
- Vista previa completa antes de descargar.
- Deshacer y rehacer cambios.
- Descarga del PDF firmado sin modificar el documento original.
- Procesamiento completamente local.

## Tecnologías

La aplicación está construida como una web estática:

- HTML5
- CSS3
- JavaScript
- PDF.js para la representación de PDF
- PDF-lib para generar el documento firmado

No requiere instalación de paquetes ni tiene un paso de compilación.

## Ejecutar localmente

Puedes servir la carpeta con cualquier servidor HTTP estático. Desde la raíz del repositorio:

```bash
python3 -m http.server 8000
```

Después, abre:

```text
http://localhost:8000
```

También puedes desplegar los archivos directamente en GitHub Pages o en cualquier hosting de sitios estáticos.

## Uso

1. Selecciona un PDF o arrástralo al área de carga.
2. Selecciona una imagen de la firma manuscrita.
3. Usa el control de sensibilidad si necesitas mejorar la eliminación del fondo.
4. Pulsa **Colocar firma** y mueve la firma dentro del documento.
5. Ajusta su tamaño, orientación o posición.
6. Repite el proceso para añadir firmas en otras páginas.
7. Abre la vista previa y descarga el PDF firmado.

Para obtener mejores resultados, utiliza una imagen con fondo claro y buena resolución.

## Estructura del proyecto

```text
.
├── index.html  # Interfaz y estructura de la aplicación
├── styles.css  # Estilos, temas y diseño adaptable
├── app.js      # Aplicación y bibliotecas PDF empaquetadas
└── README.md
```

## Privacidad

La carga y el procesamiento se realizan en el navegador. SignaPDF no incluye llamadas propias para almacenar o transmitir el PDF y la imagen de firma a un servidor.

La privacidad final también depende del hosting utilizado: para máxima privacidad, sirve la aplicación en tu equipo o mediante un despliegue que no recopile datos del usuario.

## Compatibilidad

Se recomienda usar una versión actualizada de Chrome, Edge, Firefox o Safari. Algunas funciones pueden requerir soporte del navegador para `<dialog>`, módulos JavaScript y Canvas.

## Licencia

Este repositorio no incluye actualmente un archivo de licencia. No se ha establecido un modelo de distribución explícito.
