# LRU-Cache-Simulator
A simulation of an LRU (Least Recently Used) Cache using Doubly Linked List + HashMap. This project demonstrates how caching systems (like browsers, OS, databases) manage memory efficiently.
# 🚀 LRU Cache Simulator

This project implements an **LRU (Least Recently Used) Cache** using:
- Doubly Linked List
- HashMap

## 🧠 Concepts Used
- Linked List
- Hashing
- Cache Design

## ⚡ Operations
- get(key): Returns value if exists
- put(key, value): Inserts/updates value

## 📈 Complexity
- Time: O(1)
- Space: O(n)

## ▶️ How to Run
g++ main.cpp  
./a.out

## 📌 Example
Cache capacity = 3

put(1,10), put(2,20), put(3,30)  
get(1)  
put(4,40) → removes least recently used key
