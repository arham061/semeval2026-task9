# Context-Guided Visual Framing in News

**SemEval 2027 · Task 9 · Subtask 2a · English Track**

A Natural Language Understanding group project at the University of Technology Nuremberg (UTN).

## Overview

News articles communicate information through both textual and visual framing. While language provides context, accompanying images can reinforce, complement, or contradict the perspective presented in an article.

This project investigates whether linguistic context can improve the identification of visual frames by helping vision-language models distinguish meaningful visual evidence from superficial associations.

## Research Question

**Can context-guided ranking of visual features improve multi-label image framing classification in news articles?**

## Motivation

Arora et al. (2025), in *Multi-Modal Framing Analysis of News*, identified limitations in visual framing classification, including the tendency of models to associate professional attire with economic framing.

Rather than relying solely on visual features or manually correcting specific associations through prompting, we aim to explore whether linguistic context can guide the prioritisation of relevant visual evidence.

## Proposed Approach

1. Extract linguistic context from the news article.
2. Generate descriptions of visual features using an open-weight vision-language model.
3. Compute the semantic relevance of visual features to the article.
4. Balance contextual relevance with visual salience.
5. Predict one or more visual framing categories.

The article serves as supporting context rather than directly determining the image labels.

## Experimental Design

| Experiment | Description |
|---|---|
| Image-only baseline | Reproduce the approach of Arora et al. |
| Multimodal baseline | Provide the image and article directly to the model. |
| Context-guided ranking | Prioritise visual features based on semantic relevance. |
| Combined ranking | Incorporate contextual relevance and visual salience. |

### Evaluation

- **Micro-F1:** Primary evaluation metric for overall multi-label classification performance.
- **Macro-F1:** Complementary metric for performance across individual framing categories.
- **Qualitative error analysis:** Investigation of false positives, missed frames and misleading visual associations.

## Connections to Natural Language Understanding

The project explores several concepts introduced in the NLU course:

- Contextual embeddings and semantic similarity
- Word sense disambiguation
- Semantic role labelling
- Coreference resolution
- Discourse coherence
- Natural language inference

## Dataset

The corpus is provided by the organisers of SemEval 2027 Task 9.

Participants should obtain the dataset through the [official task website](https://propaganda.math.unipd.it/semeval2027task9/) and store it locally in the `data/raw/` directory.

The original corpus is not distributed through this repository.

## Project Roadmap

- [ ] Dataset acquisition and exploration
- [ ] Literature review
- [ ] Data preprocessing
- [ ] Image-only baseline
- [ ] Multimodal baseline
- [ ] Context-guided feature ranking
- [ ] Visual salience integration
- [ ] Evaluation and error analysis
- [ ] Final report and SemEval submission

## References

- [SemEval 2027 — Task 9: Analysis of Multimodal Framing in the News](https://propaganda.math.unipd.it/semeval2027task9/)
- [Arora et al. (2025) — Multi-Modal Framing Analysis of News, EMNLP](https://aclanthology.org/2025.emnlp-main.1606/)
- [SemEval 2027](https://semeval.github.io/SemEval2027/)

## Project Status

**Early development — Dataset exploration and literature review.**

Developed as part of the Natural Language Understanding course at UTN, Winter Semester 2026/27.
