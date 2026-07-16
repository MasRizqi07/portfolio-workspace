# Tech Stack Reference

Technology stack recommendations for different project types.

## Table of Contents

- [Web Applications](#web-applications)
- [Mobile Applications](#mobile-applications)
- [Desktop Applications](#desktop-applications)
- [Backend Services](#backend-services)
- [Fullstack Projects](#fullstack-projects)
- [AI/Machine Learning](#aimachine-learning)
- [Data Engineering](#data-engineering)
- [Game Development](#game-development)
- [DevOps/Cloud](#devopscloud)

## Web Applications

### Frontend Frameworks

- **React**: Component-based, large ecosystem
- **Vue.js**: Progressive, easy to learn
- **Angular**: Enterprise-grade, opinionated
- **Svelte**: Compile-time, lightweight
- **Next.js**: React framework with SSR

### CSS Frameworks

- **Tailwind CSS**: Utility-first, highly customizable
- **Bootstrap**: Component-based, quick prototyping
- **Material-UI**: Material Design components
- **Chakra UI**: Accessible component library
- **Styled Components**: CSS-in-JS

### State Management

- **Redux**: Predictable state container
- **Zustand**: Lightweight state management
- **Recoil**: Facebook's state management
- **Context API**: Built-in React state
- **MobX**: Reactive state management

### Build Tools

- **Vite**: Fast build tool
- **Webpack**: Module bundler
- **Rollup**: Module bundler for libraries
- **esbuild**: Extremely fast bundler
- **Parcel**: Zero-config bundler

## Mobile Applications

### Cross-Platform

- **React Native**: React for mobile
- **Flutter**: Dart-based, performant
- **Ionic**: Web technologies for mobile
- **Capacitor**: Native web view container

### Native

- **Android**: Kotlin, Java
- **iOS**: Swift, Objective-C

### Mobile UI

- **React Native Paper**: Material Design
- **NativeBase**: Cross-platform components
- **UI Kitten**: Eva Design System
- **Shoutem UI**: Themeable components

## Desktop Applications

### Cross-Platform

- **Electron**: JavaScript-based
- **Tauri**: Rust-based, lightweight
- **Flutter Desktop**: Flutter for desktop

### Platform-Specific

- **Windows**: .NET, WPF, UWP
- **macOS**: Swift, Objective-C
- **Linux**: GTK, Qt

## Backend Services

### Languages

- **Node.js**: JavaScript runtime
- **Python**: Versatile, ML-friendly
- **Java**: Enterprise-grade
- **Go**: Performant, concurrent
- **Rust**: Memory-safe, performant

### Frameworks

- **Express**: Minimal Node.js framework
- **FastAPI**: Modern Python framework
- **Spring Boot**: Java enterprise framework
- **Gin**: Go web framework
- **Actix**: Rust web framework

### Databases

- **PostgreSQL**: Relational, feature-rich
- **MySQL**: Popular relational database
- **MongoDB**: NoSQL document database
- **Redis**: In-memory data store
- **SQLite**: Embedded database

### ORMs

- **Prisma**: Type-safe ORM
- **TypeORM**: TypeScript ORM
- **Sequelize**: SQL ORM for Node.js
- **SQLAlchemy**: Python ORM
- **Hibernate**: Java ORM

## Fullstack Projects

### Frameworks

- **Next.js**: React framework with SSR
- **Nuxt.js**: Vue.js framework with SSR
- **SvelteKit**: Svelte framework
- **Remix**: React framework focused on web fundamentals
- **Astro**: Content-focused framework

### BaaS

- **Supabase**: Open-source Firebase alternative
- **Firebase**: Google's BaaS platform
- **Appwrite**: Open-source BaaS
- **Amplify**: AWS BaaS platform

### Starter Stacks

- **T3 Stack**: TypeScript, tRPC, Prisma, Next.js
- **MERN**: MongoDB, Express, React, Node.js
- **PERN**: PostgreSQL, Express, React, Node.js
- **JAMstack**: JavaScript, APIs, Markup

## AI/Machine Learning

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

## Data Engineering

### Languages

- **Python**: Primary data language
- **SQL**: Database querying
- **Scala**: Spark native language

### Frameworks

- **Apache Spark**: Big data processing
- **Apache Flink**: Stream processing
- **Apache Kafka**: Event streaming
- **Apache Airflow**: Workflow orchestration
- **dbt**: Data build tool

### Data Warehouses

- **Snowflake**: Cloud data warehouse
- **BigQuery**: Google's data warehouse
- **Redshift**: AWS data warehouse
- **ClickHouse**: Open-source columnar database

## Game Development

### Engines

- **Unity**: Popular game engine
- **Unreal Engine**: High-fidelity engine
- **Godot**: Open-source engine
- **GameMaker**: 2D game engine

### Frameworks

- **Phaser**: HTML5 game framework
- **Three.js**: 3D library for web
- **Babylon.js**: 3D engine for web
- **PlayCanvas**: WebGL game engine

### Languages

- **C#**: Unity scripting
- **C++**: Unreal Engine
- **GDScript**: Godot scripting
- **JavaScript**: Web games

## DevOps/Cloud

### Infrastructure as Code

- **Terraform**: Multi-cloud IaC
- **AWS CDK**: AWS IaC framework
- **Pulumi**: General-purpose IaC
- **Ansible**: Configuration management
- **Kubernetes**: Container orchestration

### CI/CD

- **GitHub Actions**: GitHub's CI/CD
- **GitLab CI**: GitLab's CI/CD
- **CircleCI**: Cloud CI/CD platform
- **Jenkins**: Self-hosted CI/CD
- **ArgoCD**: GitOps CD tool

### Monitoring

- **Prometheus**: Metrics monitoring
- **Grafana**: Visualization
- **ELK Stack**: Log management
- **Datadog**: Cloud monitoring
- **New Relic**: APM and monitoring

### Cloud Providers

- **AWS**: Amazon Web Services
- **Azure**: Microsoft Azure
- **GCP**: Google Cloud Platform
- **DigitalOcean**: Simple cloud hosting
- **Vercel**: Serverless hosting

## Selection Criteria

### When to Choose

**React**: When you need component-based UI with large ecosystem

**Vue.js**: When you want progressive framework with gentle learning curve

**Next.js**: When you need SSR and SEO

**Node.js**: When you want JavaScript across stack

**Python**: When you need ML/data science capabilities

**Go**: When you need performance and concurrency

**Rust**: When you need memory safety and performance

**PostgreSQL**: When you need relational database with advanced features

**MongoDB**: When you need flexible schema

**Redis**: When you need fast in-memory data store

**Supabase**: When you want Firebase alternative with PostgreSQL

**Terraform**: When you need multi-cloud IaC

**Kubernetes**: When you need container orchestration

### Trade-offs

**Performance vs Development Speed**: Go/Rust vs Python/Node.js

**Type Safety vs Flexibility**: TypeScript vs JavaScript

**SQL vs NoSQL**: PostgreSQL vs MongoDB

**Serverless vs Containers**: Lambda vs Kubernetes

**Managed vs Self-hosted**: Supabase vs self-hosted PostgreSQL

## Resources

- **[ENGINEERING_STANDARDS.md](./ENGINEERING_STANDARDS.md)**: Quality standards
- **[ARCHITECTURE_GUIDELINES.md](./ARCHITECTURE_GUIDELINES.md)**: Architecture patterns

---

**Last Updated**: 2026-07-14  
**Version**: 1.0.0
