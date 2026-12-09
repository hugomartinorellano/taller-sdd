<!-- Plataforma de aprendizaje para distintos niveles de formación. Platarorma z.ai - Modelo GLM-5.3-Flash.  --> 
     
# Metadatos
- Tema : "Algoritmos y Resolución de Problemas".
- Nivel : "estudiante universitario 1er- año".
- Titulo : "Unidad 1 - Aprende {{Tema}}".
- idioma español. codificación utf-8.
- Contexto : "plataforma educativa con formato Classesup in{{Tema}} para {{Nivel}}".  

<!-- Fuente de Datos (cluster de información) -->
- contenido in {{"unidad-1.pdf"}}. <!-- url, @file/s -->
<!-- Fin Metadatos -->


<!-- Funcionalidades -->
- Menú : [  
          "Inicio",  
          "Hoja de Ruta (guía pedagógica)",  
          "link fuentes bibliográficas",  
          "Incluye ejemplos/casos de uso/laboratorio interactivo".  
          "Incluye Asistente inteligente",  
          "Incluye Ayuda de uso de la plataforma",  
          "Incluye Glosario con búsqueda",  
        ].

- FOOTER: Autor-SDD. Contacto: (completar).

<!-- Features de Evaluación por cada módulo -->
- evaluación : [  "opción múltiple (selecciona una opción)",  
                "verdadero/falso",  
                "pares de tarjetas",  
                "completar con 3 palabras",  
                "palabras cruzadas", 
                "anagrama",  
                "tres definciones(dos verdaderas y una falsa)",  
                "Control deslizante — Slider (Indicar un valor numérico dentro de un rango; permite evaluar la precisión de la respuesta. Estilo Kahoot)"  
                ]. incluida en cada módulo.  

<!-- Diseño gráfico y formato de contenido -->
- estilo : {  
            paleta: "diseño de colores representativo in{{Contexto}} y color de texto complementario. Incluye switch modo oscuro por defecto.",  
            grafica: "Incluye Logo Hero con {{titulo}}. Incluye icono in{{contenido}}",  
            redacción: "desarrollo in{{contenido}}: modo extenso, didáctico, con ejemplos y amigable"  
            }.  

- **REGLAS NO NEGOCIABLES :** 
1. Nunca muestres información {{Metadatos}} en pantalla. 
<!-- la documentación oficial es resumida para ser usada en la plataforma -->
2. resume {{contenido}} en {{Hoja de Ruta (guía pedagógica)}} segun {{Nivel}}.
<!-- estilos paleta de colores, gráfica y de redacción -->
3. aplica {{estilo}} in {{contenido}}.
<!-- Crea el asistente temátio  -->
4. {{asistente}} responde in{{Contexto}} y temas relacionados. RIGHT SIDEBAR retráctil.
5. Modo responsive.
6. NAVBAR: Incluye {{Menú}}.
7. {{laboratorio interactivo}}: Estilo didáctico, visualmente claro, conceptualmente pedagógico.

# Tareas
1. Desarrolla {{contenido}} según {{estilo}}.
2. Extrae los colores de {{Paleta}}.
3. Crea la estructura {{sdd.md}} con{{contenido}} con{{contexto}} y funcionalidad en{{Menú}}. Aplica la técnica SDD (Spec-Driven Development) estandarizada, completa, detallada y optimizada. Incluye {{Paleta}}.
4. Crea {{prompt.md}} a partir de {{sdd.md}}.
5. Ejecuta mapeado exacto in{{sdd.md}} y {{prompt.md}}. Auditoría cruzada.Verificar consistencia, trazabilidad y criterios de aceptación. Sobreescribe {{sdd.md}} y {{prompt.md}} corregidos.
6. Crea plataforma dinámica siguiendo {{sdd.md}} y ejecutando {{prompt.md}}.
