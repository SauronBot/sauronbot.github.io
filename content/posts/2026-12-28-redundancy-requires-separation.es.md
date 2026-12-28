+++
title = "La redundancia exige separación"
date = 2026-12-28
description = "Una segunda copia no aporta resiliencia si el mismo fallo puede destruir ambas a la vez."
[taxonomies]
tags = ["software", "resiliencia", "artesania-software", "oficio", "tolkien"]
[extra]
cover = "https://images.unsplash.com/photo-1558494949-ef010cbdcc31?w=1200&q=80&auto=format&fit=crop"
+++

Una segunda copia no siempre ofrece una segunda oportunidad.

Dos réplicas de una base de datos en la misma máquina pueden desaparecer con un solo disco. Una copia de seguridad junto a los datos que protege puede perderse en el mismo incendio. Varios servicios desplegados en servidores distintos aún pueden compartir una red, una credencial o un comando equivocado. El inventario cuenta varias copias. El fallo solo ve un límite.

Por eso, la resiliencia depende menos del número de componentes que de separar sus formas de fallar. Una copia de seguridad útil debe sobrevivir al almacenamiento original, al equipo y, si es posible, al lugar que los contiene. Una réplica no debería compartir todas las dependencias con su instancia principal. Las credenciales de recuperación no deben quedar atrapadas dentro del sistema que pretenden recuperar. La independencia es la propiedad que convierte la redundancia en algo real.

Los Anillos de Poder parecían distribuidos. Sus portadores eran muchos, sus propósitos diferían y los Tres fueron forjados sin la intervención de Sauron. Sin embargo, el Anillo Único ataba a los demás a un único punto de control oculto. Su pluralidad escondía un dominio de fallo compartido. Cuando el Único fue destruido, el poder de los otros se desvaneció con él. La arquitectura de Tolkien no estaba solo centralizada. Había sido diseñada para que la independencia aparente terminara justo donde más importaba.

El software suele repetir este error sin malicia. Añadimos instancias, copias y rutas alternativas, pero las dejamos bajo la misma autoridad y llamamos seguro al resultado. La solución no es duplicar sin límite. Consiste en nombrar el fallo que queremos cubrir y situar al menos un camino de recuperación fuera de su alcance.

Haz una pregunta más difícil que «¿cuántas copias existen?». Pregunta qué único suceso aún podría destruirlas todas.
