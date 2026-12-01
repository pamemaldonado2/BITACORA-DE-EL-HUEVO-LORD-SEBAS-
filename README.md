# Bitácora de LORD SEBAS

Aplicación web desarrollada con Python y Streamlit para registrar actividades, fechas y fotografías de evidencia.

## Requisitos
- Python 3.10 o superior
- pip

## Instalación
Abre una terminal dentro de la carpeta del proyecto y ejecuta:

```bash
python -m pip install -r requirements.txt
```

## Ejecutar
```bash
python -m streamlit run app.py
```

## Cómo añadir actividades
1. Abre la sección **Actividades**.
2. Escribe el nombre y la descripción de la actividad.
3. Selecciona la fecha.
4. Adjunta una fotografía si la tienes (es opcional).
5. Presiona **Guardar actividad**.

La bitácora comienza vacía para que puedas registrar nuevamente todas las actividades con sus propias fotografías. Las actividades se guardan en `actividades.json` y las fotografías en la carpeta `evidencias`. Puedes agregar tantas actividades como necesites.

## Estructura Clean Code y requisitos académicos
- **Estructura:** código separado en constantes, datos iniciales, funciones de datos, componentes visuales y aplicación principal.
- **Variables y constantes:** nombres descriptivos y constantes en mayúsculas.
- **Tipos de datos:** uso de `str`, `int`, `bool`, `list`, `dict`, `Path` y anotaciones de tipos.
- **Funciones con responsabilidad única:** cargar, guardar, contar, almacenar fotografías y mostrar secciones están separadas.
- **Condicionales:** uso de `if`, `elif` y `else` para validar datos y controlar la navegación.
- **Bucles:** uso de `for` para recorrer actividades y cuidadores.
- **Listas:** actividades iniciales y lista de cuidadores.
- **Arreglos:** uso de `array('i')` para representar si cada actividad tiene fotografía (1) o no (0).
- **Persistencia:** registros guardados en formato JSON.

## Importante
Los registros y fotografías se guardan localmente en la carpeta del proyecto. Mantén `actividades.json` y la carpeta `evidencias` junto a `app.py` para conservar los datos en ese equipo.


## Inicio limpio
Esta versión no incluye actividades precargadas ni fotografías antiguas. Al abrirla por primera vez, podrás crear todos los registros desde cero. Si deseas reemplazar una instalación anterior, extrae este ZIP en una carpeta nueva para no mezclarlo con el archivo `actividades.json` antiguo.
