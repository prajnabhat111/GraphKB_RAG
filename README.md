# Graph Augmented LLM Knowledge Engine

This is a personal PoC project that presents an idea for modern AI systems to draw inspiration from human brain. It is a memory augmented RAG system that uses 2 layers of memory to improve factual reasoning without needing to retrain. 

The human brain stores memories through a process involving different brain regions. New experiences are initially processed by the hippocampus, which plays a key role in forming and organizing memories. These memories are first stored in a temporary and fragile form. Over time, through a process called memory consolidation, they are gradually transferred to and integrated within networks of the cerebral cortex, where they become more stable and long-lasting. Repeated recall, rehearsal, or emotionally significant experiences strengthen the neural connections associated with a memory, making it easier to retrieve and more likely to persist over time.

#### Reference 

Jiyun N Shin, Guy Doron, and Matthew E Larkum. “Memories off the top of your head” (2021).

Taking inspiration from this, AI systems can be augmented with a key-value based memory system that helps us better understand humans itself or improve our systems. In today's fast moving world, achieving great results aren't as rare as it used to be a decade ago. However, it is still a challenge to do it with minimal resources. Therefore, getting up-to-date information without having to retrain transformers are of utmost importance. This is what the project aims to discover. 


#### References

- Squire LR. Memory and the hippocampus: a synthesis from findings with rats, monkeys, and humans. Psychol Rev (1992).
- Vaidya SP, Li G, Chitwood RA, Li Y, Magee JC. Formation of an expanding memory representation in the hippocampus. Nat Neurosci (2025).
- Lisman JE, Grace AA. The hippocampal-VTA loop: controlling the entry of information into long-term memory (2005).
- Vincent-Pierre Berges et al. “Memory layers at scale” (2024).
Zexue He et al. “Camelot: Towards large language models with training-free consolidated associative memory” (2024).
- Weijia Shi et al. “Flexolmo: Open language models for flexible data use” (2025).


## Gaps, Insights and Intuition:

The Hebb’s principle states "Neurons that fire together wire together" [Hebb DO. The Organization of Behavior: A Neuropsychological Theory. New York: Wiley; 1949] concept of strengthening connections Two-layered memory system.
Natural recall pattern of human brain has 2 layers
- Context level 
- Concept level


## Existing types of RAG

1. RAG
Lewis P, Perez E, Piktus A, Petroni F, Karpukhin V, Goyal N, Küttler H, Lewis M, Yih W-T, Rocktäschel T, Riedel S, Kiela D. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (2020).
2. MemoryRAG (Conversational Long-Term Memory)
J. Lei, et al. Goal-Oriented Reasoning for RAG-based Memory in Conversational Agentic LLM Systems (Goal-Mem) (2026)
3. GraphRAG (Knowledge Graph Memory RAG)
Darren Edge, Ha Trinh, Bo Yan, et al. From Local to Global: A GraphRAG Approach to Query-Focused Summarization (2024).
4. Self-Reflective / Cognitive Memory RAG (Self-RAG)
Akari Asai, Zeqiu Wu, Yizhong Wang, Avirup Sil, Hannaneh Hajishirzi Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection (2024).
5. HippoRAG 
Bernal Jimenez Gutierrez et al. “Hipporag: Neurobiologically inspired long-term memory for large language models” (2024).


## Proposed Idea

!(ArchitectureDiagram.jpg?raw=true)

A 2 layered approach to mimic the 2 stage memory management of the brain. To create the Knowledge base itself, a general purpose LLM is used which takes the external documents, extracts Named entities, creates distinct concepts with each named entity as its node and the relation between them as edges. Then using this concept level knowledge graph, the same LLM, generates context level knowledge graph that clusters the related concepts into a node called context and contains the keys to the concepts from the concept graph. 

This way when queried, the LLM extracts the context from the query, checks in the context graph, retrieves all the relavant concepts and renders it to the user. 


## Tech Stack

Framework: LangChain
LLM: Google Gemini 2.5 Flash 

## Evaluation

In progress

## Challenges

- Highly dependent on the performance of the LLM 
- Requires strong and wide range key generation mechanism 
- Up-to-date sync between the memory layers


## Extension

- Self evolving weighted knowledge graphs
- Cache memory to keep the new info temporarily and when re-iterated several times, update the KG




