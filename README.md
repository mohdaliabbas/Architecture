# Architecture
# 🧮 Simple Calculator in Three Architectures  
**Monolithic vs Serverless vs Microservices – A Practical Comparison**

This project implements the *same calculator* across **three architecture styles** to show how system design affects scaling, complexity, and real-world behavior.


---

## 🧠 What Problem Does This Solve?

It answers a simple but important question:  
**How does architecture change when the logic stays the same?**

By keeping the business logic identical across all three styles, this project:

- Makes technical trade-offs easier to understand  
- Shows how scaling and cost differ  
- Highlights design patterns in modern backend systems  

---

## 🧩 Real-World Fit

- **Monolithic:** Early-stage products, rapid development  
- **Serverless:** Event-driven systems, cost-optimized workloads  
- **Microservices:** Enterprise-scale apps needing independent ownership & scaling  

This mirrors how real engineering teams evolve their systems over time.

---

## How This Helps Teams

- Gives teams a **hands-on reference** for architecture discussions  
- Enables smarter decisions on **when to adopt microservices**  
- Makes onboarding juniors easier through clear examples  
- Improves alignment between **PMs, architects, and developers**  

---

## 📁 Project Structure

```
/calculator-demo
│── monolithic/
│── serverless/
│── microservices/
│── comparison-table.txt
│── main.py
```

Each folder contains a fully working version of the calculator.

---

## 🚀 Architectures Implemented

### 🏢 1. Monolithic
- All logic in one class  
- Shared in-memory history  
- Easiest to build & deploy  

### ⚡ 2. Serverless (Lambda-style)
- Independent functions: add, subtract, multiply, divide  
- No shared state (uses simulated DynamoDB)  
- Event-driven and pay-per-use  

### 🔧 3. Microservices
- **Calculation Service**
- **History Service**
- **Analytics Service**
- **API Gateway** to orchestrate requests  
- Most scalable, most complex  

---

## 📊 Results

A full comparison table is printed in the output showing:

- Deployment differences  
- Scaling behaviors  
- Complexity levels  
- Cost implications  

---

##  Technologies Used
- Python  
- OOP  
- Serverless patterns  
- Microservices principles  
- API Gateway simulation  
- JSON and datetime utilities  

---

##  Want to Contribute?

Feel free to open an issue or PR!

---

## ⭐ Leave a Star

If you found this project useful or educational, please ⭐ the repository.

