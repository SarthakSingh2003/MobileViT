# MobileViT-Based Lightweight Dynamic Patch Transformer for Edge-Level Intrusion Detection

# 📌 Overview

This repository contains the Jupyter Notebook implementation of a lightweight Mobile Vision Transformer (MobileViT)–based Intrusion Detection System (IDS) designed for edge and IoT environments.
The work focuses on achieving high detection accuracy with low computational overhead, making it suitable for deployment on resource-constrained devices such as IoT gateways, tablets, and embedded systems.

The implementation is based on the research work:

“MobileViT-Based Lightweight Dynamic Patch Transformer for Edge-Level Network Intrusion Detection”

# Key Objectives

Design a lightweight transformer-based IDS suitable for edge computing

Reduce model size, inference latency, and memory footprint

Preserve global contextual awareness using transformer attention

Handle class imbalance and rare attack detection

Enable dynamic patch scaling to adapt to evolving traffic patterns

# Core Features

Hybrid CNN–Transformer Architecture

Combines convolutional layers for local feature extraction

Lightweight transformer blocks for global context modeling

Dynamic Patch Scaling

Automatically adapts patch/token size based on input resolution

Avoids retraining when feature dimensions change

Data-to-Image Encoding

Network traffic features are converted into structured RGB-like images

Enables vision-based learning for intrusion detection

Class-Imbalance Handling

Uses Focal Loss to improve detection of rare and stealth attacks

Edge-Aware Optimization

Quantization-aware training

Model pruning for faster inference on low-power devices

# Requirements

Install the required dependencies using:

pip install -r requirements.txt

Main Dependencies

Python 3.9+

PyTorch

NumPy

Pandas

Scikit-learn

Matplotlib

OpenCV

Jupyter Notebook

# Experimental Highlights

Overall Accuracy: ~94%

Weighted F1-Score: ~0.94

Strong performance on:

DDoS (UDP, ICMP, TCP)

MITM

Ransomware

Improved recall for minority classes using focal loss

Efficient inference suitable for edge deployment

# Use Cases

Real-time network intrusion detection

IoT and IIoT cybersecurity

Edge AI security monitoring

Academic research and benchmarking

Lightweight transformer experimentation

Detailed evaluation metrics, accuracy/loss curves, and confusion matrices are generated within the notebook.
