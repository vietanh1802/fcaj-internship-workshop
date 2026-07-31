---
title: "Self-Assessment"
date: 2024-01-01
weight: 6
chapter: false
pre: " <b> 6. </b> "
---

During my internship at **FCAJ** from **15/6/2026** to **31/7/2026**, I had the chance to learn new things, practice what I studied at school, and apply that knowledge in a real working environment.  
My main project was **deploying a RAG system to answer multi-hop questions using the HotpotQA dataset**. Through this project, I improved my understanding of **AWS services, RAG systems, technical writing, Hugo, GitHub Actions, and debugging**.

I tried to complete my tasks responsibly, follow the internship rules, and communicate with mentors and teammates when I needed support or feedback.

Below is my self-assessment for the internship:

| No. | Criteria | Description | Good | Fair | Average |
| --- | --- | --- | --- | --- | --- |
| 1 | **Technical knowledge and skills (AWS & RAG)** | I understood and used important AWS services such as EC2, S3, IAM, and VPC endpoints. I also built and deployed a RAG pipeline for multi-hop questions on HotpotQA. | ✅ | ☐ | ☐ |
| 2 | **Ability to learn** | I learned several new AWS services and tools during the internship, but I still need more hands-on practice to use them confidently in different situations. | ☐ | ✅ | ☐ |
| 3 | **Initiative** | I tried to explore solutions and fix issues by myself, but I still need to be more proactive in planning tasks earlier and asking clearer questions when blocked. | ☐ | ✅ | ☐ |
| 4 | **Responsibility** | I completed the required worklogs, workshop content, and blog posts, but some tasks could have been prepared earlier and tracked more carefully. | ☐ | ✅ | ☐ |
| 5 | **Discipline** | I generally followed the weekly schedule, but some worklogs and blog tasks were still finished close to the deadline. | ☐ | ✅ | ☐ |
| 6 | **Willingness to improve** | I listened to mentor feedback and made improvements, but I should review my own work more carefully before asking for feedback. | ☐ | ✅ | ☐ |
| 7 | **Communication** | I can explain my work in written reports, blogs, and worklogs, but I still need more practice giving short, clear, and well-organized verbal updates to mentors. | ☐ | ☐ | ✅ |
| 8 | **Teamwork** | I joined team activities and worked with mentors and other interns, but I can still contribute more actively during group discussions. | ☐ | ✅ | ☐ |
| 9 | **Work attitude** | I followed internship rules and communicated respectfully with mentors, teammates, and the AWS Study Group community. | ✅ | ☐ | ☐ |
| 10 | **Problem-solving** | I was able to fix several technical issues, but I still need to improve the way I analyze problems step by step and document the solution clearly. | ☐ | ✅ | ☐ |
| 11 | **Contribution to the project/team** | I contributed a working RAG pipeline, blog content, and workshop documentation, but the project still has room for improvement in polish and evaluation. | ☐ | ✅ | ☐ |
| 12 | **Overall** | I completed the main internship goals and improved through the process, but I still have several skills to strengthen after the internship. | ☐ | ✅ | ☐ |

### Needs Improvement

* Improve discipline by spreading worklogs, workshop tasks, and blog writing more evenly instead of finishing them near the deadline.
* Improve communication by preparing shorter and clearer progress updates, especially when reporting directly to mentors.
* Review technical work more carefully before submission and document troubleshooting steps in a clearer way.

### Personal Contribution

**Level of self-implementation**

* I did not only copy an existing template. I designed and coded the main parts of the RAG pipeline myself, including splitting documents, creating indexes, retrieving relevant text, planning retrieval steps, and generating answers.
* I customized the project in several ways:
  * **Added features:** I added Query Decomposition, which breaks a complex question into smaller questions, and an Adaptive Hop Planner, which decides what information to search for next based on the current evidence.
  * **Added services:** I used Amazon S3 Vectors as the vector database for deployment and built a FastAPI backend with health-check and warmup endpoints.
  * **Handled data differently:** I processed a part of the HotpotQA validation dataset myself and built both BM25 and vector indexes instead of using a ready-made processed dataset.
  * **Built evaluation:** I created an evaluation flow using Exact Match and F1 scores, following the HotpotQA scoring method, instead of only testing a few sample questions.

**Short reflection**

* **Main difficulty:** The biggest limitation was infrastructure. Because the project used AWS Free Tier and did not have a GPU, the reranking step was too slow for deployment. For that reason, I had to turn off the reranker in the deployed version.
* **How I handled it:** I added a fallback path. When the reranker is off, the system still works by keeping the ranking from hybrid retrieval, which combines keyword search with vector search.
* **Future improvement:** If I have access to a GPU instance or a managed inference service later, I would enable reranking again to improve the quality of the context used for answer generation.
