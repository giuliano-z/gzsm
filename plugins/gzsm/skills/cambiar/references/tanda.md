# Tanda: un cambio pequeño de corrido

> **Estado: beta.** Probada en dos cambios pequeños de un mismo repo, sin tocar la base de datos.

En una tanda, el agente hace E3 Construir y E4 Revisar sin interrupciones, con un solo OK al principio, y entrega un PR. Sirve para sacar la ida y vuelta que no decide nada. E2 y el merge siguen siendo de una persona.

## Cuándo usarla

Se tienen que cumplir las cuatro condiciones:

- El cambio es pequeño: entra en un solo PR.
- El arreglo ya está definido: hay una spec aprobada, un test que reproduce el bug o una deuda con su solución escrita.
- No lleva migraciones y, durante la tanda, no se escribe en producción ni se usan datos reales.
- El `CLAUDE.md` del repo permite que el agente commitee en una rama.

Si falta alguna, usar el recorrido normal de Cambiar.

## 1. Antes de pedir el OK

1. **Completar E0 a E2 de Cambiar:** registro del cambio, análisis de impacto y Fase 0 de solo lectura. Si el arreglo definido no se sostiene, no es una tanda.
2. **Revisar los permisos:** rama, commit, push, PR y tests. Si falta alguno, pedirlo ahora y no a mitad de camino.
3. **Mostrar el acuerdo completo.** La persona da el OK sobre estas seis líneas, no sobre una idea general:

```
Resultado: [qué cambia para quien lo usa]
Listo cuando: [comprobaciones concretas]
No se toca: [lo que queda afuera]
Qué puede fallar: [riesgos conocidos]
Qué voy a asumir: [supuestos que la persona puede corregir]
Tope: un PR
```

## 2. Durante la tanda

- Trabajar en una rama propia. Si cambia el comportamiento, empezar por un test que falle por el motivo correcto; si no, por tests en verde que cubran el comportamiento actual.
- Ante una duda, buscar la respuesta en este orden: el acuerdo y la spec, los ADRs, cómo lo hace el repo, lo más simple de deshacer. Anotar qué se decidió, por qué y qué cuesta si está mal.
- **Frenar y preguntar** si aparece producción, datos reales, un gasto, un secreto, un mensaje a otra persona o un cambio de alcance.
- Lo que aparece fuera del acuerdo se anota como deuda o issue. No se arregla en la misma tanda.

## 3. Antes de avisar

- Lo que pide E4 en Cambiar: suite completa y linters, checklist de deploy en lo que se pueda comprobar antes del merge, CHANGELOG y versión.
- **Revisor aparte** (cumple el `/code-review` de E4)**:** un subagente con contexto limpio que recibe el código y el objetivo, no las conclusiones de quien lo escribió. Lo que encuentre se verifica antes de aplicarlo.
- Si la suite no queda en verde o el arreglo se sale del acuerdo, frenar y avisar.

## 4. El PR

El aviso lleva el enlace y tres cosas:

1. Las decisiones que tomó el agente, primero las que conviene mirar.
2. Cómo se probó, con el resultado.
3. Qué quedó sin resolver.

Si mergear publica el sistema, decirlo. El merge lo hace una persona, y después sigue E5.

## Señal de cambio

Volver al recorrido normal si hay que revertir una tanda, o si en dos seguidas la persona tuvo que intervenir antes del PR.
