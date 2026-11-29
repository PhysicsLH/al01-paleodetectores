# Conservación de trazas en paleodetectores (AL01)

Proyecto independiente de simulación relacionado con AL01, Prácticas de Verano 2027 de la Universidad de Chile.

Me interesó explorar cómo el tiempo y la temperatura pueden afectar la conservación de trazas en un material. Utilicé tres escenarios hipotéticos y comparé el cálculo de un modelo exponencial con una simulación Monte Carlo de 6000 trazas.

[Leer el cuaderno completo](AL01_Paleodetectores_cuaderno.ipynb) · [Abrir en Google Colab](https://colab.research.google.com/github/PhysicsLH/al01-paleodetectores/blob/main/AL01_Paleodetectores_cuaderno.ipynb)

## Resultados

![Conservación con el tiempo](resultados/01_conservacion_tiempo.png)

![Efecto de la temperatura](resultados/02_efecto_temperatura.png)

![Historia térmica variable](resultados/03_historia_termica.png)

En el escenario B, después de 500 millones de años, la fracción conservada fue 46.29 % a 20 °C constantes y 31.50 % cuando se incluyó un intervalo de 100 millones de años a 35 °C. La simulación Monte Carlo produjo 32.30 % para este último caso.

Los parámetros son ilustrativos. El cuaderno contiene las ecuaciones empleadas, los resultados y las referencias en formato IEEE.
