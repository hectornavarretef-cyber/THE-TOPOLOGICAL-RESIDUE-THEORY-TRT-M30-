# The Topological Residue Theory (TRT-M30) 
**Formalización Mecánica y el Paradigma Cartográfico O(1) en Lean 4**

La **Teoría del Residuo Topológico (TRT-M30)** es un marco geométrico discreto estricto que establece una parametrización algebraica y topológica para la determinación posicional de los números primos. 

Evolucionando más allá de las heurísticas aritméticas y estadísticas, este proyecto demuestra mecánicamente en Lean 4 que la primalidad carece de azar o probabilidad. Los números primos son, en esencia, *los supervivientes* topológicos de un retículo determinista de complejidad cartográfica O(1), erradicando por completo el uso de divisiones iterativas en la Unidad Lógica Aritmética (ALU).

## Arquitectura Modular del Proyecto

Todo el desarrollo ha sido certificado libre de colisiones y divergencias por el núcleo de Lean 4, garantizando convergencia sublineal y una equivalencia formal absoluta entre la cartografía de la memoria RAM y la teoría de números abstracta. 

El repositorio se estructura en los siguientes módulos fundacionales:

* **`TRT/Basic.lean`**: Define el Espacio Coprimo `M30` como un retículo discreto cilíndrico ponderado ($C \cong Z_8 \times \mathbb{N}$) y aísla axiomáticamente las proyecciones ortogonales bajo la Métrica de Lee en Norma $L_1$.
* **`TRT/Coprime.lean`**: Establece el Lema de Coprimalidad Estructural y blinda la Suprayectividad Bidimensional, permitiendo legitimar la sincronización de trayectorias y el Teorema del Isomorfismo del Superviviente.
* **`TRT/ZetaM30.lean`**: Formaliza la Función Zeta Purificada ($\zeta_{M30}$), erradicando el 73.33% del ruido basal. Aplica inecuaciones de valor absoluto sobre la sumatoria de Abel para aniquilar el error asintótico fraccional.
* **`TRT/Cartography.lean`**: Implementa la mecánica de aniquilación paramétrica ejecutable y certifica el **Teorema Puente**, el cual unifica la extracción empírica O(1) con la biblioteca platónica matemática (`Nat.Prime`).

## Ejecución y Construcción

Este proyecto es compilable empleando el gestor de paquetes de Lean (`lake`).

```bash
lake update
lake build

(Todos los teoremas han sido demostrados mecánicamente con 0 warnings y 0 sorrys en Lean 4).



--------------------------------------------------------------------------------
Autor: Héctor Navarrete Flores (2026)
Clasificación MSC2020: 11A41, 11N05, 05C12, 68Q25, 94A60.
