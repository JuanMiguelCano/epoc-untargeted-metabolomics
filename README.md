# epoc-untargeted-metabolomics
Metabolómica no dirigida LC-Orbitrap en cinco fenotipos de EPOC, con xcms en R

Informe completo (borrador): https://docs.google.com/document/d/15ql1KuiNT_3g52BBad5QgMKcRH8PJaTsCrmP3Ogv-AQ/edit?tab=t.0

Muestras de pacientes con EPOC repartidos en cinco grupos (G1 grave agudizador, G2 grave no agudizador, G3 leve, G4 fumadores sin EPOC, G5 en exacerbación) más controles (más jóvenes, solo válidos para corregir el drift). Se quería ver qué los distingue. LC-Orbitrap, positivo y negativo.

Todas las muestras se pincharon dos veces, así que hay cuatro tandas con un QC y un blanco de puente entre ellas. La segunda inyección la uso solo para comprobar que lo que sale en la primera se repite.

Procesado en R con xcms. Los parámetros de centWave salen de tres QC de cada tanda (11 ppm, picos de 6-65 s en positivo y 5-85 s en negativo).

Filtros que apliqué, los que se suelen usar,
- presente en al menos la mitad de algún grupo
- señal 5 veces mayor que el blanco, calculado antes de `fillChromPeaks` porque el relleno integra ruido en el blanco
- RSD en QC por debajo del 30% y D-ratio por debajo de 0,5
- (no pedí detección en QC, el pool era solo de controles y me habría cargado lo propio de los pacientes)

Resultados. G5 es el que más se separa en las cuatro tandas y G3 contra G4 da cero en todas. G4 vs G5 se repite en torno al 60% entre inyecciones, G1 vs G2 solo 1 de 9. Aun así, en negativo G1 vs G2 deja 36 candidatos que salen en las dos tandas con logFC casi idéntico (r=0,967), 35 de ellos más altos en G2. Siete son sulfatos de fenoles, pierden 79,957Da.

Los sulfatos y los medicamentos dibujan el mismo perfil entre grupos, en forma de M o de W. Los m/z 173 y 113 en positivo y 85 y 133,05 en negativo no lo siguen y encima eluyen en el volumen muerto, fuera. Hay un paciente que está en G2 estable y en G5 en exacerbación, y él solo reproduce la diferencia media entre los dos grupos.

También se buscaron metabolitos diferenciales entre fumadores y no fumadores, a fin también de poder saber quien realmente dice la verdad y quien no. cotinina, OH-cotinina y glucurónido de nicotina salen altos en cuatro de los diez controles. Muchos de los fumadores del grupo 5 parece que han dejado de fumar, lo cual es lógico. (para los números de historia ver correos)

El CV del TIC en QC va bajando tanda a tanda (30,2%, 6%, 2,3%, 0,9%), la primera se pinchó con la columna a medio acondicionar. Y en negativo la masa estaba descalibrada: pocos ppm en masas bajas y unos -15 ppm en los sulfatos. Cuadra con que el EASY-IC solo corrige con fluoranteno, que está abajo. Lo corregí usando compuestos que daba por buenos a lo largo del eje de m/z. Sé que es un poco circular porque no los tengo confirmados con patrón y nos lo podrían discutir, pero era lo que más sentido tenía con lo que había. Lo que saco en claro es que importa menos calibrar perfecto que llevar estándares fiables repartidos por todo el rango de masas. En negativo los tres IS que tenía eluyen antes de 2 min, y eso hay que cambiarlo.

Con Compound Discoverer esto no se podía hacer. Para rutina va bien, pero no deja cruzar duplicados ni recalibrar a posteriori.

Pendiente: IS en negativo más altos en m/z, más QC al arrancar y otra adquisición con lista de inclusión, porque 23 de los 36 siguen sin MS2. Datos de dieta.
