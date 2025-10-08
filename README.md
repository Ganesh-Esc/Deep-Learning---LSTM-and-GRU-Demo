# Understanding Gated RNNs: LSTMs and GRUs

[![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://www.tensorflow.org/)
[![Keras](https://img.shields.io/badge/Keras-D00000?style=for-the-badge&logo=keras&logoColor=white)](https://keras.io/)

A hands-on lab exploring advanced Recurrent Neural Networks (RNNs). We will cover the theory and implementation of Long Short-Term Memory (LSTM) and Gated Recurrent Units (GRU) to overcome the limitations of vanilla RNNs.

---

## 📖 Lab Overview

Vanilla RNNs are effective for tasks with **short-term dependencies**, but they struggle with **long-term context**. This is due to the **vanishing gradient problem**, where information is lost as it propagates through the network's time steps.

**Gated RNNs** provide an elegant solution. These architectures contain special "gates" that regulate the flow of information, allowing the network to selectively remember relevant context over long sequences and forget irrelevant details. In this lab, we will dive deep into the two most popular types of gated RNNs: **LSTMs** and **GRUs**.

---

## 🔬 Core Concepts: How Gated RNNs Work

### Long Short-Term Memory (LSTM)
LSTMs introduce a **cell state**, which acts like a long-term memory conveyor belt. Information can be added to or removed from the cell state via three gates:
* **Forget Gate:** Decides what information to discard from the cell state.
* **Input Gate:** Decides which new information to store in the cell state.
* **Output Gate:** Decides what to output based on the cell state.



### Gated Recurrent Unit (GRU)
GRUs are a more modern and streamlined version of LSTMs. They merge the forget and input gates into a single **update gate** and also employ a **reset gate**. GRUs are computationally more efficient as they have fewer parameters and no separate cell state.



---

## 🎯 Learning Objectives

After completing this lab, you will be able to:

1.  **Explain the Vanishing Gradient Problem:** Understand why vanilla RNNs fail to capture long-term dependencies.
2.  **Describe Gated Architectures:** Explain the fundamental components and mechanisms of **LSTM** and **GRU** cells.
3.  **Implement in Keras:** Build, train, and evaluate models using `LSTM` and `GRU` layers in Keras.
4.  **Apply to Various Tasks:** Use these advanced RNNs for applications like sentiment analysis, time series forecasting, or text generation.

---

