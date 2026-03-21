<!-- START OF FILE -->

# Convención de Commits

Este repositorio utiliza una convención estructurada para los mensajes de commit.
Esto con el fin de mantener consistencia, trazabilidad y claridad durante el desarrollo de la investigación.  

La convención a utilizar es aquella descrita en este documento.
Cualquier formato que no cumpla con dicho estandar estará fuera de norma y será considerado inválido.  

---

## Formato mensaje commit

El formato para cada mensaje principal debe seguir la regla `tipo: descripción`, con la descripción siendo siempre **breve** y en **infinitivo**. Por ende, un commit estandarizado seguirá la forma:  

`commit -m "tipo: descripción"`  

o, en caso de necesitar una descripción más extensa,  

`commit -m "tipo: descripción" -m "desarrollo"`.  

> No hay normas para la escritura en el apartado de **desarrollo** más allá de una buena ortografía, gramática y formalidad, por lo que no es necesario mantener el infinitivo.  

El **tipo** de commit dependerá de la naturaleza de este, existiendo **seis** opciones diferentes para elegir según mejor se adecue al contexto.  

- **data** -> agregar/eliminar/modificar fuente documental (ley-21233/sources).  

- **note** -> agregar/eliminar/modificar apuntes (ley-21233/notes).  

- **docs** -> agregar/eliminar/modificar documentación (ley-21233/docs); modificar README.  

- **analysis** -> actualizar análisis jurídico (ley-21233/paper).  

- **refactor** -> reorganizar archivos/directorios del repositorio sin cambios de contenido sustantivo.  

- **fix** -> corregir errores.  

<!-- END OF FILE -->
