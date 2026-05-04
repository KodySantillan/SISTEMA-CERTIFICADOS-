# Sistema de Control y Seguimiento de Certificados de Talleres Técnicos
### Escuela Profesional de Ingeniería de Sistemas y Computación – UPLA

---

## Descripción
Sistema web para el control y seguimiento del trámite de certificados de talleres técnicos, desarrollado como parte de la tesina de la EPISC – Universidad Peruana Los Andes.

## Requerimientos Funcionales Implementados

| ID    | Caso de Uso              | Descripción |
|-------|--------------------------|-------------|
| CU01  | Registrar Solicitud      | El estudiante completa un formulario con sus datos personales y los datos del taller técnico. Se genera un código de trámite único. |
| CU03  | Consultar Estado         | El estudiante ingresa su código de trámite y visualiza el estado actual y el historial de etapas del proceso. |

## Estructura del Proyecto

```
sistema-certificados/
├── index.html              ← Dashboard principal
├── pages/
│   ├── registrar.html      ← CU01: Registrar Solicitud
│   └── consultar.html      ← CU03: Consultar Estado
└── README.md
```

## Tecnologías Utilizadas
- HTML5, CSS3, JavaScript (Vanilla)
- Google Fonts – Nunito
- Font Awesome 6.4 (íconos)
- localStorage (simulación de base de datos)

## Cómo usar

1. Abre `index.html` en tu navegador
2. Haz clic en **Registrar Solicitud** para el CU01
3. Completa el formulario en 3 pasos y guarda el código de trámite generado
4. Ve a **Consultar Estado** e ingresa el código para ver el seguimiento

## Cómo subir a GitHub Pages

1. Crea un repositorio en GitHub
2. Sube todos los archivos
3. Ve a Settings → Pages → Branch: main → Save
4. Tu sistema estará disponible en: `https://tuusuario.github.io/sistema-certificados`

## Autor
Tesina – Diseño de Sistemas  
EPISC – Universidad Peruana Los Andes  
Huancayo, 2025
