# LangGraph Fundamentals (Without LLMs)

This notebook is a **hands-on introduction to LangGraph** that focuses purely on **core graph concepts** —  
**Graph, Nodes, Edges, StateGraph, and Execution Flow** — **without using any language model**.

Instead of an LLM, a **simple random function** is used to simulate node behavior, making it easier to understand how LangGraph works under the hood.

---

## 🎯 Objective

The goal of this notebook is to help learners understand:

- How LangGraph works conceptually
- How to define **nodes** and **edges**
- How **state flows** through the graph
- How execution paths change dynamically
- How LangGraph can be used **beyond LLMs**

This makes it ideal for:
- Beginners to LangGraph
- People new to agentic workflows
- Anyone wanting a mental model before adding LLMs

---

## 🧠 What This Notebook Covers

- Defining a **StateGraph**
- Creating **nodes** using Python functions
- Passing and mutating **state**
- Connecting nodes using **edges**
- Conditional branching using a **random function**
- Visualizing execution flow
- Running the graph end-to-end

---

## 🧩 Why No LLM?

Most LangGraph examples start directly with LLMs, which can hide the fundamentals.

This notebook intentionally:
- Avoids OpenAI / LLM APIs
- Avoids prompt complexity
- Focuses only on **graph mechanics**

Once these basics are clear, adding an LLM becomes trivial.


