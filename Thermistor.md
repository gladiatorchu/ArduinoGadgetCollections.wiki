### Introduction
Thermistor is a resistor whose resistance is highly dependent on temperature. It is "approximately" linear in a short range. The resistance vs temperature relationship has been studied by John S. Steinhart and Stanley R. Hart to develop the Steinhart-Hart Equation.

### Steinhart-Hart Equation

![f1]


By measuring the resistance of the thermistor at 3 different temperature can find all the A, B and C coefficients.

There is a simplified B-parameter equation as following:

![f2]

, where  T0  is the nominal temperature at 298.15K (25 °C) , where  R0  is the nominal resistance of NTC at 25 °C , where B is the coefficient of the thermistor

Given a known NTC thermistor, the Resistance (  RNTC  ) can be calculated:

![f3]

or

![f4]

[f1]: https://chart.apis.google.com/chart?cht=tx&chl=\frac{1}{T}=A%2BB*ln(R)+C(%2Bln(R))^3
[f2]: https://chart.apis.google.com/chart?cht=tx&chl=\frac{1}{T}=\frac{1}{T_0}%2B\frac{1}{B}ln(\frac{R}{R_0})
[f3]: https://chart.apis.google.com/chart?cht=tx&chl=R_{NTC}=R_0e^{B(\frac{1}{T}-\frac{1}{T_0})}
[f4]: https://chart.apis.google.com/chart?cht=tx&chl=R_{NTC}=\frac{R_{NTC}}{e^{\frac{B(T_{NTC}-(25%2B273.15))}{T_{NTC}*(25%2B273.15)}}}

