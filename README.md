# EX-02-Cross-Platform-Prompting-Evaluating-Diverse-Techniques-in-AI-Powered-Text-Summarization

## AIM
To evaluate and compare the effectiveness of prompting techniques (zero-shot, few-shot, chain-of-thought, role-based) across different AI platforms (e.g., ChatGPT, Gemini, Claude, Copilot) in a specific task: text summarization.

## Scenario:
You are part of a content curation team for an educational platform that delivers quick summaries of research papers to undergraduate students. Your task is to summarize a 500-word technical article on "The Basics of Blockchain Technology" using multiple AI platforms and prompting strategies.

Your goal is to determine which combination of prompting technique + platform provides the best summary in terms of:

Accuracy

Coherence

Simplicity

Speed

User experience

## Algorithm
1.Article Selection: Select a 500-word technical article on "The Basics of Blockchain Technology" as the input.

2.Goal Definition: Identify the target audience as undergraduate students and define the objective of producing a simple and accurate summary.

3.Basic Prompt: Provide a simple instruction asking the AI to summarize the article.

4.Role Prompt: Assign a specific role, such as a technical content writer, to the AI.

5.Context Prompt: Provide background information about the target audience and purpose of the summary.

6.Constraint Prompt: Add restrictions such as word limits, simple language, and important points to include.

7.Output Format Prompt: Specify the required structure of the final summary using headings and bullet points.

8.Evaluation: Compare the generated outputs to understand how each prompt structure affects the summary.

## Input Article

The Basics of Blockchain Technology

Blockchain is a decentralized digital ledger technology used to record and store transactions securely across multiple computers. Unlike traditional databases controlled by a central authority, blockchain distributes information among several participants in a network.

Information is stored in groups called blocks. Each block contains transaction details, a timestamp, and a cryptographic hash that connects it to the previous block. These links form a continuous chain. If someone attempts to modify previously recorded information, the cryptographic links become invalid, making unauthorized changes detectable.

Blockchain operates through a peer-to-peer network consisting of computers called nodes. These nodes maintain copies of the ledger and verify transactions using consensus mechanisms. Two common mechanisms are Proof of Work (PoW) and Proof of Stake (PoS). They help network participants agree on valid transactions without requiring a central authority.

The major features of blockchain include decentralization, transparency, security, immutability, and traceability. These characteristics make it useful in various industries. Applications include cryptocurrency transactions, banking, healthcare records, supply chain management, digital identity, and smart contracts.

Smart contracts are programs stored on a blockchain that automatically execute when predefined conditions are satisfied. They reduce manual intervention and improve transaction efficiency.

Blockchain offers several advantages, including improved data integrity, reduced dependence on intermediaries, transparency, and secure record-keeping. However, it also faces challenges such as scalability, energy consumption in certain consensus systems, regulatory uncertainty, and implementation costs.

In conclusion, blockchain is an emerging technology that provides a reliable method of maintaining shared digital records. Its applications extend beyond cryptocurrency and have the potential to transform industries by improving transparency, security, and efficiency.

## Basic Prompt

Summarize the given article "The Basics of Blockchain Technology" in a short and understandable manner.

The Basics of Blockchain Technology – Summary

Blockchain is a decentralized digital technology that stores information securely in blocks linked together. Each block contains transaction data and a unique cryptographic code, making it difficult to alter information. Transactions are verified by multiple computers in the network without a central authority. Blockchain offers security, transparency, and reliability. It is widely used in cryptocurrencies, banking, healthcare, and supply chain management. However, it faces challenges such as high energy consumption, scalability, and regulatory issues.

## Role Prompt 

Act as an experienced technical content writer. Read the article "The Basics of Blockchain Technology" and prepare a clear summary by identifying its main concepts, working process, features, applications, and limitations. 

# **The Basics of Blockchain Technology – Technical Summary**

### **1. Main Concepts**

Blockchain is a decentralized digital ledger that records transactions securely across multiple computers. Data is stored in blocks connected through cryptographic hashes, forming a continuous chain.

### **2. Working Process**

1. A user initiates a transaction.
2. The transaction is shared with the blockchain network.
3. Network participants verify the transaction using consensus mechanisms.
4. Verified transactions are added to a new block.
5. The block is linked to the previous block, creating a secure chain.

### **3. Key Features**

- **Decentralization:** No single authority controls the network.
- **Transparency:** Transactions can be viewed by authorized participants.
- **Security:** Cryptography protects stored information.
- **Immutability:** Recorded data is difficult to modify.
- **Traceability:** Transactions can be tracked and verified.

### **4. Applications**

- Cryptocurrency and digital payments.
- Banking and financial services.
- Healthcare record management.
- Supply chain tracking.
- Digital identity management.
- Smart contracts.

### **5. Limitations**

- High energy consumption in some blockchain systems.
- Limited transaction processing speed.
- High implementation costs.
- Regulatory and legal challenges.
- Difficulty in modifying incorrect recorded information.

### **Conclusion**

Blockchain is an emerging technology that provides secure, transparent, and decentralized data management. Although it has limitations such as scalability and energy consumption, it has significant potential to transform industries through reliable digital transactions and record management.

## Context Prompt

I am an undergraduate Information Technology student learning about blockchain technology. I need to understand this topic for my academic studies. Summarize the article "The Basics of Blockchain Technology" using simple English. Explain the important concepts in a way that a beginner can easily understand. 

What is a blockchain?
A blockchain is a digital record book (a ledger) that is shared across many computers instead of being kept in one place. Everyone on the network holds a copy, so no single person or company controls it.

How it works

Blocks: Data, such as transactions, is grouped into units called blocks.
Chain: Each new block is linked to the one before it, forming a chain.
Hash: Each block has a unique digital fingerprint called a hash. If someone changes the data in a block, its hash changes and the link to the next block breaks, so tampering is easy to spot.
Nodes: The computers that hold copies of the ledger are called nodes.
Consensus: Before a new block is added, the nodes must agree that it is valid. This agreement process is called consensus. Common methods are Proof of Work and Proof of Stake.

## Constraint Prompt

Summarize the article "The Basics of Blockchain Technology" by following these conditions:

1. Use simple English.

2. Keep the summary between 80 and 100 words.

3. Include the meaning, working process, important features, and applications of blockchain.

4. Mention at least two limitations.

5. Avoid unnecessary explanations.

6. Do not include information that is not present in the original article.

Blockchain is a decentralized digital technology used to store and manage transactions securely. It stores information in blocks connected through cryptographic hashes, forming a chain. Transactions are verified by network participants using consensus mechanisms before being added to the blockchain. Its important features include security, transparency, decentralization, and immutability. Blockchain is used in cryptocurrency, banking, healthcare, supply chain management, and smart contracts. However, it has limitations such as high energy consumption, slow transaction processing, scalability issues, and regulatory challenges.

## Output Format Prompt

Act as a technical educator preparing study material for undergraduate students. Summarize the article "The Basics of Blockchain Technology" using simple English. Folllow these instructions give me the short summary between  50 to 80  words with the applications and explain me the concept in a friendly manner.

Blockchain Technology – Short Summary
Blockchain is a digital system that stores information securely in blocks connected like a chain. It is decentralized, meaning no single person or organization controls it. Transactions are verified by network computers before being recorded. Its main features are security, transparency, and reliability. Blockchain is used in cryptocurrency, banking, healthcare, supply chain management, and smart contracts. However, it faces challenges such as high energy consumption and slow transaction processing.

Easy Concept to Understand 😊

Imagine a notebook shared by 10 friends. Whenever someone makes a transaction, everyone checks and verifies it before recording it. Nobody can easily change an already recorded entry. That's the basic idea behind blockchain!

## AI Platform Evaluation 

# **Comparative Analysis of Prompting Techniques and AI Platforms for Text Summarization**

### **Table 1: Comparison of Prompting Techniques**

| Prompting technique | Accuracy  | Coherence | Simplicity | Speed     | User experience             |
| ------------------- | --------- | --------- | ---------- | --------- | --------------------------- |
| Zero-shot           | Good      | Good      | Very good  | Very fast | Easy to use                 |
| Few-shot            | Very good | Very good | Good       | Fast      | Helpful with examples       |
| Chain-of-thought    | Very good | Very good | Moderate   | Moderate  | Useful for detailed tasks   |
| Role-based          | Very good | Very good | Very good  | Fast      | More relevant and organized |

### **Table 2: Comparison of AI Platforms**

| AI Platform | Accuracy  | Coherence | Simplicity | Speed | User experience               |
| ----------- | --------- | --------- | ---------- | ----- | ----------------------------- |
| ChatGPT     | Very good | Excellent | Excellent  | Fast  | Interactive and user-friendly |
| Gemini      | Very good | Very good | Very good  | Fast  | Clear and informative         |
| Claude      | Excellent | Excellent | Very good  | Fast  | Detailed and well-structured  |
| Copilot     | Good      | Very good | Very good  | Fast  | Quick and convenient          |

### **Overall Conclusion**

- **Best prompting technique:** Role-based prompting because it produces relevant, clear, and well-organized summaries.
- **Best AI platform:** ChatGPT for its simple explanations and interactive experience.
- **Best overall combination:** ChatGPT with role-based prompting.

## Result

The experiment successfully compared four prompting techniques (Zero-shot, Few-shot, Chain-of-thought, and Role-based) across four AI platforms (ChatGPT, Gemini, Claude, and Copilot) for text summarization. The comparison showed that role-based prompting with ChatGPT provides a clear, accurate, simple, and well-organized summary with a good user experience. Thus, selecting the appropriate prompting technique and AI platform improves the quality and effectiveness of AI-generated summaries.
