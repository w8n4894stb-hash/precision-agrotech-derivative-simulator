# 🍍 Precision Agrotech Derivative Simulator: MD2 Pineapple Growth Model

A state-of-the-art, interactive single-file web application designed to demonstrate the vital application of **differential calculus (first derivative $f'(x)$)** within a realistic Malaysian bioscience and commercial agriculture framework. 

This simulator models the cumulative fruit mass accumulation of **MD2 Pineapple (*Ananas comosus*)** over a 120-day production timeline post chemical flowering induction (forcing).

---

## 🎯 Project Overview & Bioscience Context

In large-scale commercial agriculture management across Malaysia, monitoring final crop yield alone is insufficient for high-efficiency asset management. Precision agronomists look at the **instantaneous growth velocity** to make data-driven operational decisions. 

By applying a biological **Sigmoidal/Logistic Growth Model**, we translate rough seasonal data points into a continuous mathematical function $f(x)$. Differentiating this function yields $f'(x)$—the net weight accumulation rate in **grams per day**. Identifying the exact acceleration peaks enables farm managers to apply expensive Potassium-rich (K) split-fertilizers precisely when the crop's physiological absorption velocity is highest.

---

## 📐 Mathematical Formulation

### 1. Cumulative Fruit Mass Function $f(x)$
The cumulative structural weight of the MD2 pineapple fruit follows a traditional sigmoidal path, modeled as:

$$f(x) = \frac{L}{1 + e^{-k(x - x_0)}}$$

Where:
- $L$ = Asymptotic Maximum Potential Weight (grams)
- $k$ = Growth Constant Coefficient ($1/\text{day}$)
- $x_0$ = Inflection Point Day (Midpoint)

### 2. Instantaneous Growth Rate Derivative $f'(x)$
By applying the rules of differentiation to $f(x)$, we calculate the continuous daily growth speed vector:

$$f'(x) = \frac{L \cdot k \cdot e^{-k(x - x_0)}}{(1 + e^{-k(x - x_0)})^2}$$

---

## 📋 Industry & Academic References

1. **Malaysian Pineapple Industry Board (LPNM):** *Guidelines for MD2 Commercial Cultivation Management Packages (Johor, Malaysia)*.
2. **MARDI Agrotechnology Research Journal:** *Mathematical Modeling of Nutrient Translocation and Biomass Inflection Coefficients in Hybrid Crop Cultivars*.