# 📦 OCR de IDs de Shipping Containers

Este proyecto implementa un **pipeline híbrido de detección y OCR** para identificar, validar y hacer seguimiento de códigos ISO 6346 en contenedores marítimos.
Combina **YOLOv8** para detección de regiones y caracteres con **EasyOCR** como método de respaldo.

---

## 🔍 Descripción del pipeline

El sistema procesa imágenes o video de contenedores y devuelve:

* **Bounding boxes** de regiones de interés (`cn-11`, `cn-4`, `cn-7`, `iso-type`).
* **Reconstrucción del código del contenedor** mediante YOLO-char o EasyOCR.
* **Validación ISO 6346** con cálculo de *check digit*.
* **Asignación de track ID** para seguimiento en video.
* **Confidence score** del código detectado (YOLO char o EasyOCR).
* **Video anotado** guardado en la carpeta `videos/` con prefijo `label_`.

---

## ⚙️ Flujo de procesamiento

1. **Preprocesamiento**

   * Se convierte cada frame a escala de grises y luego a RGB.
   * Se normaliza el tamaño para entrada en los modelos YOLO.

2. **Detección de regiones (YOLO-IDs)**

   * Se detectan áreas como `cn-11`, `cn-4`, `cn-7`, `iso-type`.
   * Se usa `.track()` para asignar un `track_id` persistente a cada contenedor.
   * Se selecciona la predicción de **mayor confidence por clase**.

3. **Reconocimiento de caracteres (YOLO-char)**

   * Se realiza detección carácter por carácter dentro de cada crop.
   * Se ordenan los caracteres según orientación (horizontal/vertical).
   * Se reconstruye el texto final por clase (`cn-11`, `cn-4`, `cn-7`).

4. **OCR de respaldo (EasyOCR)**

   * Se aplica OCR al crop o a la reconstrucción de caracteres.
   * Se obtiene texto + confidence por bloque detectado.
   * Se calcula el **confidence promedio** para el código detectado.

5. **Validación ISO 6346**

   * Se arma el **code-container** (11 caracteres).
   * Se calcula el *check digit* (último dígito).
   * Solo se acepta un código si cumple la validación.
   * Si no es válido → se descarta.

6. **Selección final**

   * Si existe un código válido por YOLO-char → se prioriza.
   * Si no, se usa EasyOCR como respaldo.
   * Se guarda también el `track_id` y `confidence`.
   * La lógica mantiene en pantalla **el mismo track\_id** y solo reemplaza si aparece un código con **mayor confidence**.

7. **Visualización y logging**

   * Se genera un frame anotado con:

     * Bounding boxes.
     * Código detectado.
     * `track_id` y `confidence (2 decimales)`.
   * Se imprime en consola un log **solo cuando aparece un código nuevo válido o con mayor confidence**.

---

## 📝 Diagrama de Flujo

```mermaid
flowchart TD
    A[Video de contenedor] --> B[Frame actual]
    B --> C[YOLO ID Detection / tracking]
    C -->|Crop de región| D[YOLO Char Detection]
    D -->|Chars detectados| E[Reconstrucción de texto]
    E --> F[EasyOCR en crop o reconstrucción]
    
    D --> G[Texto YOLO Char]
    F --> H[Texto EasyOCR]
    
    G --> I[Validación ISO 6346 + Check Digit]
    H --> I[Validación ISO 6346 + Check Digit]

    I --> J{Código válido?}
    J -->|Sí| K[Seleccionar por mayor confidence]
    J -->|No| L[Descartar]

    K --> M[Mostrar en video: Código + Track ID + Confidence]
    M --> N[Guardar JSON de salida]

```


---

## 📌 Notas

* La detección se centra en los códigos ISO 6346 (11 caracteres).
* Solo se muestran en pantalla los códigos **válidos** con su check digit correcto.
* El sistema soporta **seguimiento multi-contenedor** con track IDs persistentes.

---