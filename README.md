# Assignment-3 Advance Mathematics by Dr. Suresh Raikwar

### Overview  
This assignment applies a non-linear transformation to NO2 air quality data and estimates the parameters of a probability density function (PDF).

---

### Dataset  
- Source: India Air Quality Data (Kaggle)  
- Feature used: NO2  

---

### Methodology  

#### Step 1: Transformation  
Each value x is transformed as:  

z = x + a_r sin(b_r x)

where:  
a_r = 0.05 (r mod 7)  
b_r = 0.3 ((r mod 5) + 1)

---

#### Step 2: PDF Model  

p̂(z) = c · exp(-λ (z - μ)²)

Parameters estimated using:  
- μ = mean(z)  
- σ² = var(z)  
- λ = 1 / (2σ²)  
- c = 1 / sqrt(2πσ²)

---

### Results  
- μ = 25.8079  
- λ = 0.001460  
- c = 0.02156  

---

### Outputs
- Histogram of transformed data  
- Fitted probability density curve  

Saved plots:  
- z_distribution.png  
- fitted_pdf.png  

---

### Tools  
Python, NumPy, Pandas, Matplotlib, Seaborn  

---

### Notes  
- Dataset loaded using latin1 encoding  
- Column used: no2  
- Missing values removed using dropna()  

---

### Author  
Roll Number: 102303230  
Name: Harditya Vir Singh Ghuman