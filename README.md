# ⚛️ Quantum Random Number Generator & Quantum Dice Simulator

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:141E30,50:243B55,100:00C9FF&height=220&section=header&text=QUANTUM%20RANDOMNESS&fontSize=38&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Exploring%20Randomness%20Through%20Quantum%20Computing&descAlignY=60&descSize=15" width="100%" alt="Quantum Randomness animated banner"/>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Internship-1M1B-blueviolet?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/AICTE-Collaboration-blue?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/IBM-SkillsBuild-052FAD?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Python-3.x-yellow?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Qiskit-Quantum%20Computing-6929C4?style=for-the-badge"/>
</p>

<p align="center">
  <b>A hands-on quantum computing project exploring superposition, quantum measurement, random number generation, and probability through Qiskit.</b>
</p>

<p align="center">
  <a href="https://colab.research.google.com/drive/1SPodcCipEAuuOo2GPB1Tws7135ViLxzM?usp=sharing">
    <img src="https://img.shields.io/badge/🚀_OPEN_PROJECT_IN-GOOGLE_COLAB-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white" alt="Open project in Google Colab"/>
  </a>
</p>

---

## 🌌 About the Project

Can quantum computers generate randomness using the fundamental principles of quantum mechanics?

This project explores that question by implementing a **Quantum Random Number Generator (QRNG)** and a **Quantum Dice Simulator** using Python and Qiskit.

By applying Hadamard gates to qubits and measuring their quantum states, the project demonstrates how probabilistic quantum outcomes can be converted into classical random values.

The project includes three experiments:

- 🪙 Quantum Coin Flip
- 🔢 Four-Qubit Random Number Generator
- 🎲 Six-Sided Quantum Dice Simulator

---

## 🎯 Project Objectives

- Understand the fundamentals of quantum computing.
- Explore qubits and quantum superposition.
- Implement Hadamard gates using Qiskit.
- Generate binary outcomes through quantum measurement.
- Build a four-qubit random number generator.
- Simulate a six-sided dice using rejection sampling.
- Visualize and analyse quantum measurement results.

---

## ⚡ Project Highlights

<table>
<tr>
<td width="50%" align="center">

### 🪙 Quantum Coin Flip

One qubit is placed into an equal superposition using a Hadamard gate and measured to generate 0 or 1.

</td>
<td width="50%" align="center">

### 🔢 Quantum RNG

Four qubits generate 16 possible binary outcomes, representing decimal values from 0 to 15.

</td>
</tr>
<tr>
<td width="50%" align="center">

### 🎲 Quantum Dice

Three qubits generate eight possible outcomes. Rejection sampling keeps six valid outcomes representing dice faces 1–6.

</td>
<td width="50%" align="center">

### 📊 Data Visualization

Measurement counts, probability distributions, and statistical observations are analysed using Python visualization libraries.

</td>
</tr>
</table>

---

## 🧠 Quantum Computing Concepts

| Concept | Application in This Project |
|---|---|
| Qubits | Basic units of quantum information |
| Superposition | Creates a combination of possible qubit states |
| Hadamard Gate | Places qubits into equal superposition |
| Measurement | Converts quantum states into classical binary outcomes |
| Probability | Helps analyse the distribution of outcomes |
| Rejection Sampling | Converts three-qubit outcomes into six valid dice faces |

### Quantum Circuit Workflow

```text
       Initialize Qubits
              |
              v
       Apply Hadamard Gate
              |
              v
       Create Superposition
              |
              v
       Measure Quantum States
              |
              v
       Obtain Binary Outcomes
              |
              v
       Analyse and Visualize
              |
              v
       Random Number / Dice Result
```

---

## 🛠️ Technologies Used

<p align="center">
  <img src="https://skillicons.dev/icons?i=python&theme=dark" alt="Python"/>
  <img src="https://cdn.simpleicons.org/jupyter/F37626" width="48" height="48" alt="Jupyter"/>
  <img src="https://cdn.simpleicons.org/googlecolab/F9AB00" width="48" height="48" alt="Google Colab"/>
  <img src="https://cdn.simpleicons.org/numpy/013243" width="48" height="48" alt="NumPy"/>
  <img src="https://cdn.simpleicons.org/plotly/3F4F75" width="48" height="48" alt="Data visualization"/>
</p>

- Python
- Qiskit
- Qiskit Aer
- NumPy
- Matplotlib
- Google Colab

---

## 🔬 Implementation Methodology

**Step 1 — Environment Setup**

Install and import the required Python and Qiskit libraries.

**Step 2 — Quantum Coin Flip**

Create a one-qubit circuit, apply a Hadamard gate, and measure the result.

**Step 3 — Quantum Random Number Generator**

Create a four-qubit circuit and apply Hadamard gates to all four qubits.

**Step 4 — Measurement and Conversion**

Measure the qubits and convert binary measurement outcomes into decimal numbers.

**Step 5 — Quantum Dice Simulator**

Create a three-qubit circuit. Reject the outcomes 000 and 111 to retain six valid dice outcomes.

**Step 6 — Result Analysis**

Generate charts, inspect measurement counts, and compare observed frequencies with theoretical probabilities.

---

## 📊 Theoretical Results

### Four-Qubit Quantum Random Number Generator

| Parameter | Value |
|---|---:|
| Number of qubits | 4 |
| Possible outcomes | 16 |
| Decimal range | 0–15 |
| Probability per outcome | 6.25% |

### Quantum Dice Simulator

| Parameter | Value |
|---|---:|
| Number of qubits | 3 |
| Total possible outcomes | 8 |
| Valid dice outcomes | 6 |
| Rejected outcomes | 0 and 7 |
| Probability per accepted face | Approximately 16.67% |
| Theoretical acceptance rate | 75% |

*These are theoretical expectations. Actual simulator measurement frequencies can vary with the number of shots.*

---

## 🚀 Run the Project

<p align="center">
  <a href="https://colab.research.google.com/drive/1SPodcCipEAuuOo2GPB1Tws7135ViLxzM?usp=sharing">
    <img src="https://img.shields.io/badge/CLICK_HERE_TO_RUN_MY_PROJECT-Open%20Google%20Colab-orange?style=for-the-badge&logo=googlecolab&logoColor=white" alt="Run project in Google Colab"/>
  </a>
</p>

**Your project notebook:**

https://colab.research.google.com/drive/1SPodcCipEAuuOo2GPB1Tws7135ViLxzM?usp=sharing

### Instructions

1. Click the Google Colab link above.
2. Open the notebook using your Google account.
3. Run the setup and installation cells.
4. Execute the notebook cells in order.
5. Observe the quantum circuit outputs and visualizations.
6. Review the generated measurement counts and results.

---

## 📈 Learning Outcomes

Through this project, I gained practical experience in:

- Understanding quantum computing fundamentals.
- Working with qubits and superposition.
- Creating quantum circuits using Qiskit.
- Running quantum simulations using Qiskit Aer.
- Understanding quantum measurement and probability.
- Implementing rejection sampling.
- Visualizing and analysing experimental outcomes.

---

## ⚠️ Limitations

- This project uses a quantum simulator, not a physical quantum computer.
- Results may vary because of finite simulation shots.
- The project is an educational demonstration, not a certified physical quantum random-number generator.
- It is not intended to provide cryptographically secure random numbers.

---

## 🔮 Future Scope

- Run quantum circuits on real quantum hardware.
- Compare simulated and hardware-generated results.
- Explore quantum noise and measurement errors.
- Improve the statistical analysis and visualization.
- Extend the project to additional quantum probability experiments.

---

## 🙏 Acknowledgements

I sincerely thank **1M1B, AICTE, and IBM SkillsBuild** for providing this opportunity to learn and explore quantum computing.

AI assistance was used for learning support and documentation improvement. The project author is responsible for understanding and reviewing the implementation and results.

---

## 👨‍💻 Author

**Ankur Bhar**

**Project:** Quantum Random Number Generator and Quantum Dice Simulator Using Qiskit

**Internship:** 1M1B Quantum Computing Virtual Internship

**Year:** 2026

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00C9FF,50:243B55,100:141E30&height=120&section=footer" width="100%" alt="Decorative footer"/>
</p>

<p align="center">
  <b>Exploring the future of computing, one qubit at a time. ⚛️</b>
</p>
