# 06_AI_Machine_Learning

AI and machine learning projects including LLM apps, RAG, computer vision, NLP, and more.

## Purpose

This category houses all AI/ML projects. AI/ML is a distinct discipline with its own tools, frameworks, and practices.

## Goals

Projects in this category should:

- Implement AI/ML algorithms
- Use appropriate ML frameworks
- Handle data preprocessing
- Train and evaluate models
- Deploy ML models
- Monitor model performance

## Recommended Tech Stack

### Languages

- **Python**: Primary ML language
- **R**: Statistical computing
- **Julia**: High-performance computing

### Frameworks

- **TensorFlow**: Google's ML framework
- **PyTorch**: Facebook's ML framework
- **Scikit-learn**: Classical ML algorithms
- **Keras**: High-level neural networks

### LLM Frameworks

- **LangChain**: LLM application framework
- **LlamaIndex**: Data framework for LLMs
- **Haystack**: NLP framework
- **Transformers**: Hugging Face library

### Vector Databases

- **Pinecone**: Managed vector database
- **Weaviate**: Open-source vector database
- **Qdrant**: Open-source vector database
- **Milvus**: Open-source vector database
- **pgvector**: PostgreSQL extension

## Folder Convention

Organize by AI type:

```
06_AI_Machine_Learning/
├── llm-apps/
├── rag-applications/
├── computer-vision/
├── nlp/
├── recommendation-systems/
├── ml-experiments/
└── ai-automation/
```

## Naming Convention

Use kebab-case for project names:

- `llm-chatbot`
- `rag-document-search`
- `image-classification`
- `sentiment-analysis`
- `recommendation-engine`

## Architecture Recommendation

### ML Pipeline Architecture

```
src/
├── data/
│   ├── preprocessing/
│   ├── augmentation/
│   └── loading/
├── models/
│   ├── training/
│   ├── evaluation/
│   └── inference/
├── utils/
└── config/
```

### LLM Application Architecture

```
src/
├── agents/
├── chains/
├── memory/
├── tools/
├── prompts/
└── utils/
```

## Best Practices

### Do's

- **Version control**: Track model versions
- **Data versioning**: Track data versions
- **Experiment tracking**: Use MLflow, Weights & Biases
- **Model evaluation**: Comprehensive evaluation metrics
- **Testing**: Test ML pipelines
- **Documentation**: Document models and experiments
- **Monitoring**: Monitor model performance in production
- **Reproducibility**: Ensure reproducible experiments

### Don'ts

- **Don't skip evaluation**: Evaluate models thoroughly
- **Don't ignore bias**: Check for model bias
- **Don't skip documentation**: Document everything
- **Don't skip monitoring**: Monitor production models
- **Don't ignore reproducibility**: Ensure reproducibility
- **Don't skip testing**: Test ML pipelines

## Future Expansion

As this category grows, consider:

- **Model registry**: Central model registry
- **Feature store**: Central feature store
- **ML pipeline**: Automated ML pipeline
- **MLOps platform**: Full MLOps platform

## Project Checklist

Before starting an AI/ML project:

- [ ] Define problem and success metrics
- [ ] Collect and prepare data
- [ ] Choose appropriate framework
- [ ] Design model architecture
- [ ] Set up experiment tracking
- [ ] Implement evaluation metrics
- [ ] Plan deployment strategy
- [ ] Set up monitoring

## Resources

- **[ENGINEERING_STANDARDS.md](../ENGINEERING_STANDARDS.md)**: Quality standards
- **[CODING_STANDARDS.md](../CODING_STANDARDS.md)**: Coding practices
- **[ARCHITECTURE_GUIDELINES.md](../ARCHITECTURE_GUIDELINES.md)**: Architecture patterns

---

**Last Updated**: 2026-07-14
