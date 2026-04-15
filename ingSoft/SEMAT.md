## **Motivación**
**En diciembre del 2009, Ivar Jacobson, Bertrand Meyer y Richard Soley hicieron un "llamado a la acción" con el nombre de "Iniciativa SEMAT" (Software Engineering Method And Theory).**

**Este llamado aparece en el "journal" Dr. Dobb's y se invita a toda la comunidad de la ingeniería de software a participar en la refundación de la ingeniería de software como una disciplina basada en una teoría sólida.**

**En concreto, se establecieron dos objetivos inmediatos:**
- **Diseñar un "kernel" de elementos esenciales a toda ingeniería  de software.**
- **Definir una base teórica sólida para la ingeniería de software.**
## **El Kernel de SEMAT** 
**El kernel de SEMAT es la  primera respuesta a la iniciativa SEMAT. Posteriormente el Kernel evoluciona hacia un estándar OMG (Object Management Group) llamado "Essence" ("La Esencia de la Ingeniería de Software")**

**El estándar Essence define:**
- **Un conjunto de elementos esenciales que deben progresar en toda ingeniería de un sistema de software.**
- **Un conjunto de mecanismos que explican cómo estos elementos esenciales se relacionan para el éxito de la ingeniería de un sistema de software.**
- **Un lenguaje gráfico y un lenguaje textual para expresar los elementos actuales y eventuales extensiones al kernel.**
## **¿Cómo se organiza el kernel?**
**Se tienen 3 áreas de interés:**
- **Cliente:  Todo lo que tiene que ver con el uso real y la explotación del sistema de software que se va a producir.**
- **Solución: Todo lo relacionado con la especificación y el desarrollo del sistema de software.**
- **Esfuerzo: Todo lo que tiene que ver con el equipo y la forma en que abordan su trabajo.**
## **Alphas: Elementos Esenciales**
**Los elementos esenciales de toda ingeniería de un sistema de software se conocen como Alphas. Cada Alpha define un conjunto de estados que deben ser progresados y por tanto representan la "salud" del proyecto o iniciativa.**

**Proporcionan el terreno común para la definición de métodos y prácticas de ingeniería de software. El estándar Essence define como base los siguientes Alphas:**
**Requisitos, Stakeholders, Oportunidades, Sistema de Software, Trabajo, Forma de trabajo, y Equipo.**
**![[Pasted image 20260309150241.png]]**

**Los Alphas tienen estados que representan su *progreso* y *salud.***
**Sistema de software:**
- **Con arquitectura seleccionada.**
- **Demostrable.**
- **Usable.**
- **Listo.**
- **Operacional.**
- **Retirado.**
**Forma de trabajo:**
- **Con principios establecidos.**
- **Con bases establecidas.**
- **En uso.**
- **En su lugar.**
- **Trabajando bien.**
- **Retirado.**
**Requisito:**
- **Concebido.**
- **Acotado.**
- **Coherente.**
- **Aceptable.**
- **Tratado.**
- **Cumplido.**
**Estructura de un alpha**
**![[Pasted image 20260309150931.png]]**
## **Contexto y uso del kernel de SEMAT**
**Hasta ahora hemos usado las palabras "iniciativa", "ingeniería de un sistema de software" y "proyecto". Todas estas palabras hacen referencia a un esfuerzo temporal con el objeto de producir algún producto de software. En una primera instancia esta podría parecer una característica más, pero en realidad es esencial:**
**¡EL KERNEL DE SEMAT SE USA PARA EVOLUCIONAR INICIATIVAS!**
## **Características del Kernel de SEMAT**
**El kernel de SEMAT está pensado para alcanzar las siguientes tres características:**
- **Es concreto y se puede actuar en base al Kernel: el lenguaje gráfico permite definir tarjetas que pueden ser usadas para trabajar colaborativamente en la evaluación del estado del proyecto y definir los pasos siguientes con miras a progresar en la iniciativa.**
- **Es extensible: el Kernel propone un conjunto básico de Alphas y sus mecanismos, pero a la vez permite la inclusión de nuevos Alphas específicos a otras áreas.**
- **Es práctico:** el checklist para determinar el estado en que uno se encuentra en cada Alpha (y por ende determinar la "salud" de la ingeniería de un sistema de software) es concreto y permite una rápida evaluación.
## Prácticas
Una forma **probada** de abordar **sistemática y verificablemente** un aspecto **específico** de un problema.
- ***Probada:*** se ha hecho antes, ha sido exitosamente comunicada a otros, y ha sido aplicada repetidamente con resultados consistentes.
- ***Sistemática:*** se puede articular, tiene principio y fin, y cuenta una historia en pedazos usables.
- ***Verificable:*** incluye su propia verificación, dándole una meta clara y una forma de medir logro.
- ***Específica:*** no trata de abordar el problema completo.
Por lo tanto, pueden ser:
- Desarrolladas, aprendidas y adoptadas separadamente.
- Combinadas con otras prácticas para crear formas de trabajo coherentes y fáciles de entender.
El kernel de SEMAT permite la expresión de prácticas en términos de Alphas existentes y nuevos.
![[Pasted image 20260309152620.png]]
**Separar prácticas es fundamental:**
- Se expresan como unidades modulares separadas y distintas en términos de Alphas y mecanismos.
- El equipo puede escoger si usa o no alguna.
## Tarjetas de estados
Recordemos que el Kernel de SEMAT definido en el estándar Essence define un lenguaje gráfico. Este lenguaje gráfico permite diseñar y representar los distintos Alphas con tarjetas físicas que pueden ser trabajadas en la práctica. Las tarjetas se usan para determinar el estado actual de un proyecto o iniciativa y para determinar los requisitos del siguiente estado.

$$
\frac{I}{Area\,\,total} = \frac{puntos\,\,dentro}{total\,\,de\,\,puntos}
$$