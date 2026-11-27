# Project Report: Nour — AI & Chatbots Learning Assistant

**Team:** [add names]  
**Course / class:** [add course]  
**Published chatbot:** https://abdelkhalek-5.github.io/nour-ai-learning-assistant/ (verify availability after deployment completes)

## Introduction

A chatbot is software that communicates with people through text or voice. Chatbots can help learners find explanations and practice material when they need it. This project is a small learning assistant for AI and chatbot fundamentals. Its topic choice supports student understanding of AI as well as responsible, human-centred AI learning described in UNESCO’s student competency framework.

## Problem Statement

Students new to AI may encounter unfamiliar terms such as machine learning, NLP, and chatbot design. They need an approachable way to review these concepts, ask common questions, and practise key ideas. This prototype organizes a starter set of answers in one conversational interface.

## Objectives

- Explain selected AI and chatbot concepts in plain language.
- Answer common questions about AI, machine learning, NLP, and conversation design.
- Suggest short practice questions and trustworthy next-step resources.
- Apply organized knowledge, interaction design, and iterative feedback in a student project.

## Methodology

The team selected the Learning Assistant track and scoped a starter topic: AI and chatbot fundamentals. We identified common learner questions, grouped them by topic, wrote concise answers, and linked relevant learning resources. We designed a responsive interface with a welcome message, topic navigation, suggested prompts, and an answer-rating interaction. The team should then test a published version with at least three users, record feedback, and revise unclear or missing content.

## Implementation

Nour is implemented as a static web app using HTML, CSS, and JavaScript. Its knowledge base is stored in `knowledge.js` as topics, keywords, answers, follow-up prompts, and reference links. The chatbot normalizes a question and scores keyword matches; when a strong match is unavailable, it explains its supported topics and offers choices. This makes the prototype predictable and easy to edit, but it does not use NLP or a generative model to understand open-ended language. Feedback ratings are stored in the browser on the current device only. The project can be published from the repository root using GitHub Pages.

## Results

The prototype includes six learning topics plus greeting, quiz-answer, and feedback entries. It can explain AI, machine learning, NLP, chatbots, and conversation design; ask three review questions; provide a sample answer key; and link to additional resources. In a local developer trial, the chatbot explanation and quiz responses worked. An unrelated question initially matched too broadly; after tightening the keyword match, the same question reached the fallback and related-topic suggestions. **Independent user-testing results:** [replace with the number of testers and a summary of their actual feedback after testing the live link]. **Deployment URL:** [add after publishing].

## Discussion

The topic navigation and suggested prompts make supported content easy to discover. Keeping answers in one small knowledge file makes the content straightforward to review and update. The keyword matcher can miss synonyms or ambiguous questions, and the starter knowledge base does not cover a complete course. Because feedback remains in local browser storage, the project team cannot collect it centrally. These limits should be explained to testers; future updates can add more reviewed questions, improve matching, and use an agreed feedback collection method.

The app should not be described as a fully AI-powered conversational system: its current responses are curated and selected by keyword matching. This transparent scope is suitable for demonstrating chatbot conversation design and knowledge organization, while also showing where a richer NLP system could be added later.

## Conclusion and Recommendations

Nour demonstrates how a focused knowledge base and clear conversation flow can support introductory learning. Next, the team should publish the site, verify it on mobile and desktop, test it with at least three users, and document changes based on their feedback. Future work could broaden course coverage, add bilingual content, improve question matching, and collect feedback in a way that the team can review with users' consent.

## References

- UNESCO, [AI competency framework for students](https://www.unesco.org/en/articles/ai-competency-framework-students).
- Google, [Machine Learning Crash Course](https://developers.google.com/machine-learning/crash-course).
- IBM, [What is a chatbot?](https://www.ibm.com/think/topics/chatbots).
