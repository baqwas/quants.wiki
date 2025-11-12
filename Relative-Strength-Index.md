The RSI is a **relative momentum oscillator** used to measure the speed and change of price movements. It is critical for confirming or challenging signals by assessing whether a stock is overbought or oversold. 

### What You See in the Chart 

The RSI panel shows a single line oscillating between 0 and 100, with two key horizontal lines overlaid: 30 and 70. 

### Interpretation: Overbought and Oversold 

The primary use of the RSI is to identify extreme conditions that suggest a correction is imminent. 

| RSI Value Range | Interpretation | Implication for Trading | 
|-----------------|----------------|-------------------------| 
| **Above 70** | **Overbought**. The stock has risen too far, too fast. | A sharp **reversal** or **pullback** is likely. | 
| **Below 30** | **Oversold**. The stock has fallen too far, too fast. | A **bounce** or **rally** is likely. | 
| **50 Line** | **Centerline**. Crossing above 50 suggests a growing bullish trend; crossing below 50 suggests a growing bearish trend. | Used to gauge the direction of the underlying momentum. | 

## How to Combine MACD and RSI 
While your script only uses MACD for the primary signal, you should use RSI to validate that signal:
* **Valid Bullish Signal (MACD BULLISH)**: 
  The best signals occur when the MACD crosses up while the RSI is **below 70**. This confirms the stock is moving up from a normal or oversold level, giving the rally room to run. 
  * _Caution_: 
    A bullish crossover when the RSI is already above 70 is risky, as the price is overbought and a correction is likely to follow shortly. 
* **Valid Bearish Signal (MACD BEARISH)**: 
  The best signals occur when the MACD crosses down while the RSI is **above 30**. This confirms the stock is moving down from a normal or overbought level, giving the drop room to continue. 
  * _Caution_: 
     A bearish crossover when the RSI is already below 30 is risky, as the price is oversold and a bounce is likely to follow shortly.

By looking at both indicators on the chart panels, you gain a comprehensive view of the stock's momentum, which is the foundation of technical analysis. 