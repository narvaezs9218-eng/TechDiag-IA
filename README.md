# TechDiag-IA

![Banner del Proyecto](img/banner.png)

# TechDiag-IA

> Sistema experto en consola basado en reglas de encadenamiento hacia adelante para el diagnóstico explicable de fallas de hardware en computadores.

![Licencia](https://img.shields.io/badge/Licencia-MIT-blue)
![Python](https://img.shields.io/badge/Python-3.x-green)

## 1. Descripción y Funcionalidades
- **Captura guiada de síntomas:** Evalúa 6 indicadores críticos de hardware (encendido, pitidos POST, video, reinicios, errores de disco y ruidos/ventiladores) mediante validación estricta binaria (`1 = Sí` / `0 = No`).
- **Motor de inferencia explicable:** Aplica reglas de prioridad (`R1` a `R6`) mediante encadenamiento hacia adelante para identificar la causa raíz probable sin depender de librerías externas.
- **Reporte técnico accionable:** Entrega el diagnóstico del componente afectado, el nivel de criticidad (`ALTA`, `MEDIA-ALTA`, `MEDIA` o `BAJA`), la regla activada y una recomendación correctiva paso a paso.

## 2. Captura de Pantalla (Demo)
![Captura de la aplicación](img/demo.png)

## 3. Instalación y Uso en 3 Pasos
1. Clona este repositorio:
   ```bash
   git clone [https://github.com/](https://github.com/)[tu-usuario]/techdiag-ia.git
   cd techdiag-ia

4. Ecosistema Open Source Utilizado
Lenguaje: Python 3

Control de versiones: Git y GitHub

Editor de código: Visual Studio Code / Thonny IDE

Diseño gráfico: GIMP (creación de banner y capturas de demostración)

Documentación: LibreOffice Writer y Markdown

5. ¿Cómo Contribuir?
¡Las contribuciones son bienvenidas! Si deseas mejorar este proyecto:

Abre un Issue describiendo tu sugerencia o el error encontrado.

Haz un Fork de este repositorio.

Crea una rama nueva (git checkout -b mejora/nueva-regla).

Realiza tus cambios y haz un Commit claro (git commit -m "feat: agrega nueva regla de diagnóstico").

Sube tu rama (git push origin mejora/nueva-regla) y abre un Pull Request.

6. Licencia
Este proyecto se distribuye bajo la licencia MIT. Consulta el archivo LICENSE para más detalles.

¿Por qué elegimos esta licencia? Elegimos la licencia MIT porque es permisiva y fomenta la máxima adopción académica y comunitaria, permitiendo que otros estudiantes o técnicos utilicen, adapten o integren este motor de diagnóstico en sus propios proyectos con el único requisito de mantener el reconocimiento de autoría.

7. Autores
John Sebastian Narvaez Duran — @tu_usuario_github

[Nombre Integrante 2 — Opcional] — @usuario_github_2

Proyecto desarrollado para la asignatura Software de Código Abierto — Ingeniería de Software (4.º Semestre), Institución Universitaria de Colombia (IUDC).
