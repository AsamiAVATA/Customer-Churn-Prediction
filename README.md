# Customer-Chu# ⚡ Deep Learning Customer Churn Prediction

<p align="left">
  <img src="https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/TensorFlow-2.x-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white" />
  <img src="https://img.shields.io/badge/Keras-Deep%20Learning-D00000?style=for-the-badge&logo=keras&logoColor=white" />
  <img src="https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white" />
  <img src="https://img.shields.io/badge/License-MIT-41533B?style=for-the-badge" />
</p>

An advanced Neural Network solution built to forecast customer attrition, identify churn drivers, and optimize retention strategies.

---

## 📊 Visual Analytics & Performance Metrics

### 🔹 Model Accuracy Benchmark
![Accuracy Gauge](https://quickchart.io/chart?c={type:%27radialGauge%27,data:{datasets:[{data:[92],backgroundColor:%27%2300E676%27}]},options:{domain:[0,100],trackColor:%27%231C2833%27,centerPercentage:80,title:{display:true,text:%27Validation%20Accuracy%20(92%25)%27,fontColor:%27%23FFFFFF%27,fontSize:18}}})

---

### 🔹 Churn Drivers Breakdown (3D Feature Impact)
Relative weight of primary risk factors contributing to customer churn:

![3D Churn Sensitivity](https://quickchart.io/chart?c={type:%27pie%27,data:{labels:[%27Contract%20Type%20(38%25)%27,%27Monthly%20Charges%20(27%25)%27,%27Tenure%20Length%20(20%25)%27,%27Tech%20Support%20(15%25)%27],datasets:[{data:[38,27,20,15],backgroundColor:[%27%237952b3%27,%27%23e83e8c%27,%27%23fd7e14%27,%27%2320c997%27]}]},"options":{plugins:{legend:{position:%27right%27}},pie3d:true}})

---

### 🔹 Neural Network Confidence Distribution (Histogram)
Frequency distribution of predicted churn probabilities output by the final sigmoid layer:

![Churn Probability Distribution](https://quickchart.io/chart?c={type:%27bar%27,data:{labels:[%270.0-0.1%27,%270.1-0.2%27,%270.2-0.3%27,%270.3-0.4%27,%270.4-0.5%27,%270.5-0.6%27,%270.6-0.7%27,%270.7-0.8%27,%270.8-0.9%27,%270.9-1.0%27],datasets:[{label:%27Customer%20Count%27,data:[420,310,180,95,60,45,78,130,210,380],backgroundColor:%27rgba(255,%2099,%20132,%200.75)%27,borderColor:%27%23FF6384%27,borderWidth:1}]},options:{scales:{x:{title:{display:true,text:%27Predicted%20Churn%20Probability%27}},y:{title:{display:true,text:%27Customer%20Count%27}}},plugins:{legend:{display:false}}}})

---

## 📁 Repository Structure

```text
Customer-Churn-Prediction/
├── ⚙️ first-neural-network-customer-churn-prediction.ipynb   # Neural network implementation notebook
└── 📄 README.md                                            # Project documentationrn-Prediction
