# 05_Fullstack_Projects

Complete applications with both frontend and backend including Next.js, MERN, T3 Stack, and more.

## Purpose

This category houses fullstack projects that include both frontend and backend. Fullstack projects demonstrate end-to-end capability.

## Goals

Projects in this category should:

- Include both frontend and backend
- Demonstrate full development lifecycle
- Show integration between layers
- Handle data flow end-to-end
- Deploy as complete applications

## Recommended Tech Stack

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

## Folder Convention

Organize by stack:

```
05_Fullstack_Projects/
├── nextjs/
├── nuxtjs/
├── sveltekit/
├── remix/
├── t3-stack/
├── mern/
└── pern/
```

## Naming Convention

Use kebab-case for project names:

- `nextjs-saas-platform`
- `nuxtjs-blog`
- `sveltekit-dashboard`
- `remix-ecommerce`
- `t3-stack-app`

## Architecture Recommendation

### Monolithic Architecture

```
src/
├── frontend/
│   ├── components/
│   ├── pages/
│   └── services/
├── backend/
│   ├── controllers/
│   ├── services/
│   └── models/
└── shared/
    ├── types/
    └── utils/
```

### Modern Fullstack (Next.js)

```
src/
├── app/
├── components/
├── lib/
├── server/
└── types/
```

## Best Practices

### Do's

- **Separate concerns**: Clear separation between frontend and backend
- **Type safety**: Use TypeScript across stack
- **API contracts**: Define API contracts clearly
- **Error handling**: Handle errors at all layers
- **Testing**: Test frontend, backend, and integration
- **Documentation**: Document API and components
- **CI/CD**: Test and deploy full stack
- **Monitoring**: Monitor all layers

### Don'ts

- **Don't mix concerns**: Keep frontend and backend separate
- **Don't skip type safety**: Use TypeScript
- **Don't skip integration testing**: Test end-to-end
- **Don't ignore errors**: Handle errors at all layers
- **Don't skip documentation**: Document everything
- **Don't skip monitoring**: Monitor all layers

## Future Expansion

As this category grows, consider:

- **Monorepo**: Use Nx or Turborepo for multiple fullstack apps
- **Shared components**: Extract common fullstack components
- **Microservices**: Split into microservices if needed
- **API gateway**: Add API gateway for multiple services

## Project Checklist

Before starting a fullstack project:

- [ ] Choose framework and stack
- [ ] Design database schema
- [ ] Design API contracts
- [ ] Set up frontend
- [ ] Set up backend
- [ ] Configure CI/CD
- [ ] Set up monitoring
- [ ] Plan testing strategy

## Resources

- **[ENGINEERING_STANDARDS.md](../ENGINEERING_STANDARDS.md)**: Quality standards
- **[CODING_STANDARDS.md](../CODING_STANDARDS.md)**: Coding practices
- **[ARCHITECTURE_GUIDELINES.md](../ARCHITECTURE_GUIDELINES.md)**: Architecture patterns

---

**Last Updated**: 2026-07-14
