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

<p align="center">
  <img src="images/Docs/container_example_label.jpg" alt="Container Example Label" height="250"/>
</p>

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

   <p align="center">
      <img src="images/Docs/vertical_to_horizontal.jpg" alt="Container Example Crops Label" height="350"/>
   </p>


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
    A[Video stream de entrada de Camiones] --> B[Frame individual]
    B --> C[YOLO ID Detection + Tracker]
    C -->|Crop de región de interés del container| D{Tipo de crop?}

   %% Rama horizontal
    D -->|Horizontal| H0[Crop Horizontal]
    H0 --> H1[YOLO Characters Detection]
    H0 --> H2[EasyOCR en crop horizontal]
    H1 --> H3[Texto YOLO Char]
    H2 --> H4[Texto EasyOCR]

    %% Rama vertical
    D -->|Vertical| V0[Crop Vertical]
    V0 --> V1[YOLO Characters Detection]
    V1 --> V2[Reconstrucción de texto en horizontal]
    V2 --> V3[EasyOCR en crop reconstruido]
    V1 --> V4[Texto YOLO Char]
    V3 --> V5[Texto EasyOCR]

    %% Validación (fusión de ramas)
    H3 --> I[Validación ISO 6346 + Check Digit]
    H4 --> I
    V4 --> I
    V5 --> I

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


## Video de ejemplo

[![Demo del Video](images/Docs/0919.gif)](https://www.youtube.com/watch?v=rty7IgW4ovA)

👉 Mira el video aquí: [YouTube](https://www.youtube.com/watch?v=rty7IgW4ovA)
