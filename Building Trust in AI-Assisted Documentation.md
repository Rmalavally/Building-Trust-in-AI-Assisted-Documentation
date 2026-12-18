# Building Trust in AI-Assisted Documentation

*Roopa Malavally | December 2026 | Independent technical exploration.* 

## My Perspective and Recommendation

### Professional Experience
My professional experience shapes my approach to this technical exploration. Early in my career, I built knowledge systems and documentation functions at Yodlee and Pervasive Software. At AMD, I scaled documentation for the open-source ROCm software stack, including HIP, working with Sphinx, reStructuredText (RST), and Diátaxis. At ServiceNow, I worked on AI-assisted content strategy and analytics; at d-Matrix, I documented inference SDKs and explored information architecture for AI readers through my thought leadership article. 

Most recently, I developed the Van Gogh Documentation Framework, an independent experiment to explore how AI agents with distinct roles collaborate to draft, review, and critique technical content. 

### Enhance DocsFab, Not Replace It

The objective of this proposal is to explore how DocsFab can deliver trustworthy documentation faster, with fewer tokens and less human effort, without compromising accuracy or usability.

DocsFab layered evaluation process and independent review requirements provide a strong foundation. To achieve this, I will primarily focus on Step 8, **"Evaluate document quality"**, in the `review-documentation` workflow. 

Before implementing these recommendations, I would start by understanding how the team currently uses DocsFab, how it measures documentation quality, and where technical writers and subject matter experts (SMEs) encounter challenges. These insights would help me prioritize the recommendations in this proposal. 

The goal is not a faster first draft. It is less total time and effort to deliver documentation that is accurate, useful, and approved.

### Focus Areas
My intent is to evaluate three areas:

* **Documentation quality**: Is the content accurate and useful?
* **Evaluator reliability**: Can we trust the evaluation results?
* **Workflow efficiency**: Can we achieve the same or better quality with fewer tokens, less time, and less human effort?


## Exploring DocsFab 

Nearly five years of working on AMD ROCm documentation, followed by my experiences at ServiceNow and d-Matrix, taught me that fluent, well-written content is not necessarily accurate. Much of the responsibility for reviewing and validating content rested with technical writers and SMEs. As AI and agents take on a greater role, how do we ensure the same level of quality and accuracy? 

I began my DocsFab exploration with this question in mind. 

### Installation and Workflow Discovery

>[!NOTE]
> According to the DocsFab public documentation, DocsFab is an alpha project. I would confirm these observations and recommendations against the team's internal implementation and capabilities.

A focused review of the public documentation and GitHub repository, with AI assistance, followed by a hands-on exploration of DocsFab, revealed a strong foundation. 

Using the DocsFab installation documentation, I completed the following activities:

1. Installed DocsFab in an Ubuntu (24.04.5) WSL2 environment (Node v24.24.0, npm 11.21.3) from commit `7c7c950a370e7f3dc718cf36aa6b0cc30c6d0aa0`, which reports version `0.0.1-dev+7c7c950a370e7f3dc718cf36aa6b0cc30c6d0aa0`.
2. Identified the eight available workflows and examined the eight stages of the `review-documentation` workflow, with a focus on the final quality evaluation step.
3. Configured Nemotron 3.5 Lightning through the NVIDIA API Catalog and confirmed model connectivity.
4. Attempted a read-only review of the DocsFab installation documentation.  
5. Observed runtime safeguards enforcing skill-loading prerequisites.
6. Identified an opportunity to evaluate whether an agent follows the rules and recovers when it's corrected.

>[!NOTE]
> The exploration was limited to installation, workflow discovery, model configuration, and one attempted model-assisted review. It did not include a complete document quality evaluation or a comprehensive repository audit. 

**Observations**
* The clone, `npm ci`, and global installation completed successfully.
* `docsfab list` showed eight available workflows: `bootstrap`, `review-documentation`, `create-documentation`, `update-documentation`, `restructure-documentation`, `readiness`, `release-documentation-readiness`, and `audit-documentation`. 
* `docsfab plan review-documentation` displayed the eight stages of the documentation review workflow without requiring model configuration.

![Workflow discovery, review plan, and provider selection](images/docsfab-4.png)

Inspecting the review plan helped me understand how DocsFab separates different aspects of documentation review before arriving at its final quality assessment.

**My recommendation**: retain this layered approach and explore ways to further improve reliability, reduce computational cost, and increase its value to technical writers and SMEs.

### Step 8: Evaluating Documentation Quality 

How does Step 8, `Evaluate Document Quality`, use the evidence from Steps 1 through 7? Do technical writers and SMEs agree with its findings? How much time, how many tokens, and how much human review effort are required to arrive at a reliable assessment? 

These are questions I would investigate. 

**My recommendation** is to assess the reliability of Step 8 while measuring time, token usage, cost, retries, and human review effort across the entire workflow. DocsFab already evaluates documentation across three areas: trustworthy information, transferable understanding, and effective experience. I would build on this approach rather than introduce another quality framework.

### Lessons from the Live-Agent Session

I configured the `nvidia-nemotron-3.5-lightning-30b-a3b-pi` using the NVIDIA API Catalog. My live diagnostic checks passed provider connectivity and inference. The read-only agent started with 14 available skills, eight workflows, and quality pack `docsfab-default@1.0.0`.

![DocsFab read-only live-agent startup](images/docsfab.png)

I asked the agent to review only the installation instructions for the first-time Ubuntu WSL2 user, checking prerequisites, command validity, verification steps, and consistency with the available repository content. I requested source locations and a clear line between confirmed issues, suggestions, and insufficient evidence, without editing files. 


![Installation documentation request](images/docsfab-2.png)

The agent tried to read repository evidence before loading the required documentation skill. DocsFab blocked at least eight attempts and provided guidance on resolving the error. I interrupted the session after observing repeated unsuccessful attempts. No complete review was performed. 


![Blocked error messages](images/docsfab-3.png)

Given that I tested only one model configuration on one task, I cannot determine the cause. While DocsFab successfully prevented the agent from proceeding, the agent was unable to recover in this session. Every unsuccessful attempt potentially adds time and consumes tokens without producing a useful result.

* [Read-Loop Supervision in DocsFab](https://docs.nvidia.com/docsfab/reference/status-and-configuration/read-loop-supervision)

### Initial impressions of DocsFab and its documentation
I found the installation process straightforward and appreciated being able to explore workflows without configuring a model.

The documentation is comprehensive. However, as a first-time user, I found that understanding concepts such as compositions, harnesses, and model qualification required additional reading. 

On first launch, DocsFab automatically updated some local files. Although the update completed successfully, a clearer message explaining the update and whether any user action was required would have been helpful. 

**My recommendation**: Consider a simpler, task-oriented learning path for technical writers and SMEs, with practical examples and clearer guidance on interpreting results and recovering from unsuccessful operations.

## Evolving DocsFab: Recommendations
My exploration of DocsFab identified areas worth investigating: 

* Evaluate if agents or models will recover from unsuccessful operations.
* Reduce repeated attempts that consume time and tokens.
* Compare documentation quality across test runs, not just execution speed.
* Expand support for Sphinx and RST where appropriate.

### Measuring Better Documentation
I would evaluate a set of pages, some with deliberately introduced errors and others with the correct content. For example, I would introduce an incorrect Node.js version requirement in a copy of the installation instructions and check whether DocsFab identifies it. 

I would also assess which errors were caught, what was incorrectly flagged, whether a new reader could complete the task, and how long human review took. Unsuccessful attempts would also count toward the total time and token usage.

### Evaluating by Content Type: Diátaxis at AMD
Using the Diátaxis approach at AMD helped me learn that different types of documentation serve different purposes. Should a tutorial and an API reference guide be evaluated using the same criteria? 

| Content type | Evaluation question |
|---|---|
| Tutorial | Can a learner complete the exercise? |
| How-to guide | Can a user accomplish the task? |
| Reference | Are parameters, defaults, constraints, and behaviors accurate and complete? |
| Explanation | Does the user understand the concepts? |

**My recommendation**: Consider the purpose of the documentation when evaluating its quality. A tutorial and an API reference should not necessarily be judged by the same criteria. 

### A Different Perspective: Human and AI Readers

My article, *IA for AI: The New Reader That Doesn't Use the Nav Bar*, explored how AI agents find and use technical information. I would bring this perspective to DocsFab and view documentation as a product, not just the output of a workflow.

**My recommendation**: Evaluate whether both humans and AI agents can find, understand, and correctly apply the documentation. 

### Evaluating the Evaluator: Van Gogh
My Van Gogh Documentation Framework explored how AI agents with separate responsibilities could collaborate to create, review, and refine documentation.

During one experiment, the Reviewer agent flagged six potential technical issues, including apparently fabricated sample output. However, not all findings were independently verified. This raised another question: how do we know that the evaluator itself is right?

DocsFab already requires review to be independent of the author. How effective is this independent review in identifying technical errors and assessing documentation quality? 

**My recommendation**: Compare the AI evaluator's findings with those of technical writers and SMEs. Can it identify genuine errors? Does it miss important issues? Does it flag information that is already correct? 

* [Van Gogh Documentation Framework](https://github.com/Rmalavally/Agentic-Documentation-Framework)
* [Documentation Quality in DocsFab](https://docs.nvidia.com/docsfab/about/core-concepts/documentation-quality)

### Improving Speed and Token Efficiency: ServiceNow and Van Gogh
My experience with AI-assisted content at ServiceNow and Van Gogh raised an important question: are we reducing the overall workload or simply transferring it from writers to reviewers?

**My recommendation**: Explore ways to:

* Send only relevant information to the model.
* Use traditional automated checks for objective tasks, such as broken links and formatting errors.
* Use smaller models for simpler tasks and more capable models for complex reviews.
* Avoid repeated reviews that add little value.

I would measure the total time, token usage, cost, and human effort required to produce approved documentation, including unsuccessful attempts and retries.

### Model Selection
I would first review the existing evaluation results for the models in DocsFab's registry before recommending a model. 

That said, my recommendation is to start with a small set of models from DocsFab's existing registry:

* Nemotron 3.5 Lightning for routine assessments.
* Nemotron 3 Super for more complex technical reviews.
* GPT-6 Sol as a model from a different family for comparison.

Using the same documentation and evaluation criteria, I would compare quality, processing time, token usage, and human review effort before recommending a model. I suggest exploring NeMo Evaluator as a complementary tool, while Fern can support documentation publishing and the user experience.

>[!NOTE]
>These are candidates for evaluation, not established recommendations based on measured performance. 

### Sphinx and RST Support
DocsFab's published source coverage includes Sphinx tests using sample files, but does not establish coverage of actual Sphinx site builds. Based on my ROCm experience, I would explore how DocsFab performs on existing Sphinx projects, including website builds, navigation, and cross-references.

* [Documentation Source Coverage in DocsFab](https://docs.nvidia.com/docsfab/resources/evaluation/source-coverage)

### Governance and Human Accountability
My experience establishing documentation functions taught me the importance of defining responsibilities. 

Technical writers assess clarity and usability. SMEs confirm technical accuracy, and designated approvers decide what gets published. Higher-risk changes require additional scrutiny.

Anyone contributing technical content, including engineers who write occasionally, should have a simple way to get started. I would work within DocsFab's existing security controls and consult the appropriate teams to ensure compliance with NVIDIA's security, privacy, licensing, and legal requirements. 

## References

- [DocsFab Documentation](https://docs.nvidia.com/docsfab/about)
- [DocsFab GitHub Repository](https://github.com/NVIDIA-AI-Blueprints/docsfab)
- [Documentation Quality in DocsFab](https://docs.nvidia.com/docsfab/about/core-concepts/documentation-quality)
- [Documentation Source Coverage in DocsFab](https://docs.nvidia.com/docsfab/resources/evaluation/source-coverage)
- [Read-Loop Supervision in DocsFab](https://docs.nvidia.com/docsfab/reference/status-and-configuration/read-loop-supervision)
- [Evaluate Document Quality](https://docs.nvidia.com/docsfab/reference/quality/skills/assess-and-evaluate/evaluate-document-quality)
- [Evaluating DocsFab](https://docs.nvidia.com/docsfab/resources/evaluation)
- [DocsFab Support Matrix](https://docs.nvidia.com/docsfab/reference/support-matrix)
- [Installed Execution Compositions](https://docs.nvidia.com/docsfab/reference/status-and-configuration/execution-compositions)
- [NeMo Evaluator](https://docs.nvidia.com/nemo/evaluator/)
- [Van Gogh Documentation Framework](https://github.com/Rmalavally/Agentic-Documentation-Framework)



