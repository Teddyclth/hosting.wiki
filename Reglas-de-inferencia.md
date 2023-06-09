___
## 4. **Reglas de inferencia**
___
La inferencia es la forma en la que obtenemos conclusiones en base a datos y declaraciones establecidas.

Un argumento, por ejemplo es una inferencia, donde las premisas son los datos o expresiones conocidas y de ellas se desprende una conclusión.

Una inferencia puede ser: Inductiva, deductiva, transductiva y abductiva.

+ ### Inductiva (de lo particular a lo general)
  
  **Ejemplo**

Un joven le dice a un amigo, tu todos los días dices mentiras, y el contesta, no es cierto, ayer en todo el día no dije una sola mentira.

la inferencia inductiva es la ley general que se obtiene de la observación de uno o más casos y no se puede asegurar que la conclusión sea verdadera en general.
  
+ ### Deductiva (de lo general a lo particular)

  **Ejemplo**

se sabe que siempre que llueve hay nubes, concluimos que el día de hoy que está lloviendo hay nubes.

Es deductiva cuando tenemos un caso que analiza odos los posibles resultados y de acuerdo a las premisas sólo hay una posible situación, en este caso decimos que la situación única es la conclusión. Estamos seguros de que si las premisas son verdaderas entonces la conclusión también lo es.

La inferencia deductiva es la única aceptada como válida en matemáticas y computación para hacer comprobaciones y sacar conclusiones.

+ ### Abductiva
Es semejante a la deductiva, también utiliza la estrategia de analizar todas las posibilidades, pero en este caso hay varios casos que se pueden presentar.

  **Ejemplo**

Si se sabe que siempre que llueve hay nubes y se sabe que hay nubes se puede concluir que llueve, pero no se tiene la certeza, es necesario conocer más información para poder verificar la validez.
___
## Reglas de Inferencia deductiva
___

+ ### Modo Ponendo Pones (MPP)

Afirmar afirmando

  **Ejemplo**

Si tengo apendicitis, entonces me deben extraer el apéndice y tengo apendicitis, entonces me deben extraer el apéndice

Si tengo apendicitis, entonces me deben extraer el apéndice p → q

Tengo apendicitis p

Entonces me deben extraer el apéndice

p → q

p

q

+ ## Modus Tollendo tollens (MTT)

Negar Negando

Se niega el consecuente entonces se niega la conclusión

**Ejemplo**

Si tengo apendicitis, entonces me deben extraer el apéndice y no me deben extraer el apéndice , entonces no tengo apendicitis

Si tengo apendicitis, entonces me deben extraer el apéndice p → q

No me deben extraer el apéndice ¬ q

Entonces no tengo apendicitis ¬ p

p → ¬ q

¬ q

¬ p

+ ### Modus Tollendo Ponens (TP)

Cuando podemos elegir cualquiera de dos enunciados unidos por una disyunción, pero ambos no pueden ser falsos.

TP significa negando afirmo.

**Ejemplo**

He ido al cine o me he ido de compras, no he ido de compras por tanto, he ido al cine

He ido al cine o me he ido de compras p V q

No he ido de compras ¬q

Por tanto, he ido al cine p

p V q

  ¬q

p

+ ### Silogismo Hipotetico (SH)

Si una causa se sigue una consecuencia, y ésta consecuencia es a su vez causa de una segunda consecuencia, se puede decir que esa primera causa es causa de esa segunda consecuencia.

El patrón de razonamiento consta de dos premisas condicionales. La consecuencia es otra proposición condicional

A esta ley se le llama también la regla de la cadena

**Ejemplo**

Si dos rectas son perpendiculares, entonces se intersecan y si dos rectas se intersecan, entonces no son paralelas por lo que concluimos que si dos rectas son perpendiculares, entonces no son paralelas

Si dos rectas son perpendiculares, entonces se intersecan p → q

si dos rectas se intersecan, entonces no son paralelas q → ¬ r

si dos rectas son perpendiculares, entonces no son paralelas p→ ¬ r

p → q

q → ¬ r

p→ ¬ r

+ ### Silogismo Disyuntivo (DS)

Dadas tres premisas, dos de ellas implicaciones, y la tercera una disyunción en la cual sus miembros son los antecedentes de los condicionales, podemos concluir en una nueva premisa en forma de disyunción, cuyos miembros serán los consecuentes de las dos implicaciones.

**Ejemplo**

Si llueve, entonces las calles se mojan y Si la tierra tiembla, los edificios se caen, como Llueve o la tierra tiembla, entonces Las calles se mojan o los edificios se caen

Si llueve, entonces las calles se mojan p → q

Si la tierra tiembla, los edificios se caen r → s

Llueve o la tierra tiembla p V r

Las calles se mojan o los edificios se caen q V s

p → q

r → s

p V r

q V s

+ ### Simplificacion Disyuntiva (SD)

Si disponemos de dos premisas que corresponden a dos implicaciones con el mismo consecuente, y sus antecedentes se corresponden con los dos miembros de una disyunción, podemos concluir con el consecuente de ambas implicaciones.

**Ejemplo**

Helado de fresa o helado de vainilla y Si tomas
helado de fresa, entonces repites o Si tomas
helado de fresa, entonces repites entonces repites

Helado de fresa o helado de vainilla p V q

Si tomas helado de fresa, entonces repites p → r

Si tomas helado de vainilla, entonces repites q → r

Luego, repites r

p V q

p → r

q → r

r