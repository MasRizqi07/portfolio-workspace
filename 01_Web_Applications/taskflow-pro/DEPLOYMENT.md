# Deployment Guide

This guide covers deploying TaskFlow Pro to production.

## Prerequisites

- Domain name
- PostgreSQL database (Railway, Supabase, or AWS RDS)
- Redis instance (Upstash, Redis Labs, or AWS ElastiCache)
- S3-compatible storage (AWS S3, Cloudflare R2, or MinIO)
- Vercel account (for frontend)
- Railway/AWS account (for backend, optional if using Vercel for both)

## Frontend Deployment (Vercel)

### 1. Prepare for Deployment

```bash
# Build the application
npm run build

# Test production build locally
npm start
```

### 2. Deploy to Vercel

1. Push your code to GitHub
2. Import project in Vercel:
   - Go to [vercel.com](https://vercel.com)
   - Click "Add New Project"
   - Import your GitHub repository
3. Configure environment variables in Vercel dashboard:
   ```env
   DATABASE_URL=your-database-url
   REDIS_URL=your-redis-url
   NEXTAUTH_SECRET=your-secret-key
   NEXTAUTH_URL=your-domain-url
   ```
4. Deploy

### 3. Custom Domain

1. Add custom domain in Vercel dashboard
2. Configure DNS records:
   - A record: `@` → Vercel IP
   - CNAME: `www` → Vercel domain
3. Enable SSL (automatic with Vercel)

## Backend Deployment Options

### Option 1: Vercel Serverless (Recommended)

Deploy both frontend and backend on Vercel using API routes.

**Pros:**
- Simple deployment
- Automatic scaling
- No server management
- Free tier available

**Cons:**
- Limited execution time
- Cold starts
- Limited background jobs

### Option 2: Railway (Recommended for Full Backend)

Deploy backend as a separate service on Railway.

**Setup:**

1. Create Railway account
2. Create new project
3. Add PostgreSQL service
4. Add Redis service
5. Deploy your backend code
6. Configure environment variables

**Environment Variables:**
```env
DATABASE_URL=$DATABASE_URL
REDIS_URL=$REDIS_URL
JWT_SECRET=your-jwt-secret
```

### Option 3: AWS ECS

For enterprise deployments.

**Setup:**

1. Create ECS cluster
2. Configure task definitions
3. Set up load balancer
4. Configure auto-scaling
5. Deploy using CI/CD pipeline

## Database Setup

### PostgreSQL

**Railway:**
1. Create PostgreSQL service
2. Get connection string from dashboard
3. Add to environment variables

**Supabase:**
1. Create project
2. Get connection string from settings
3. Run migrations: `npx prisma migrate deploy`

**AWS RDS:**
1. Create RDS instance
2. Configure security groups
3. Get connection string
4. Run migrations

### Redis

**Upstash:**
1. Create Redis database
2. Get REST URL
3. Add to environment variables

**Redis Labs:**
1. Create Redis Cloud database
2. Get connection string
3. Add to environment variables

## Storage Setup

### AWS S3

1. Create S3 bucket
2. Configure CORS policy
3. Create IAM user with S3 access
4. Add credentials to environment variables:
   ```env
   S3_ACCESS_KEY=your-access-key
   S3_SECRET_KEY=your-secret-key
   S3_BUCKET=your-bucket-name
   S3_REGION=your-region
   ```

### Cloudflare R2

1. Create R2 bucket
2. Create API token
3. Add credentials to environment variables

## Environment Variables

### Required

```env
# Database
DATABASE_URL=postgresql://user:password@host:5432/dbname

# Redis
REDIS_URL=redis://host:6379

# Authentication
NEXTAUTH_SECRET=your-secret-key-min-32-chars
NEXTAUTH_URL=https://your-domain.com

# Storage (optional)
S3_ACCESS_KEY=your-access-key
S3_SECRET_KEY=your-secret-key
S3_BUCKET=your-bucket-name
S3_REGION=us-east-1
```

### Optional

```env
# Monitoring
SENTRY_DSN=your-sentry-dsn

# Analytics
NEXT_PUBLIC_GA_ID=your-google-analytics-id

# Email (for notifications)
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=your-email
SMTP_PASSWORD=your-password
```

## CI/CD Pipeline

### GitHub Actions

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - uses: actions/setup-node@v3
        with:
          node-version: '18'
      - run: npm ci
      - run: npm run build
      - run: npm test
      - uses: amondnet/vercel-action@v20
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.ORG_ID }}
          vercel-project-id: ${{ secrets.PROJECT_ID }}
          vercel-args: '--prod'
```

## Monitoring

### Application Monitoring

**Sentry:**
1. Create Sentry project
2. Add SENTRY_DSN to environment variables
3. Initialize Sentry in app

**Vercel Analytics:**
- Enabled in Vercel dashboard
- Provides performance metrics

### Uptime Monitoring

**UptimeRobot:**
1. Create monitor for your domain
2. Configure alert notifications
3. Set up status page (optional)

## Security

### SSL/TLS

- Vercel provides automatic SSL
- Configure HSTS headers in next.config.js
- Use HTTPS for all external requests

### Environment Variables

- Never commit .env files
- Use Vercel/Railway environment variable management
- Rotate secrets regularly
- Use different secrets for staging/production

### Rate Limiting

- Configure rate limiting in API routes
- Use Redis for distributed rate limiting
- Implement IP-based limiting

## Backup Strategy

### Database Backups

**Railway:** Automatic daily backups
**Supabase:** Automatic backups with point-in-time recovery
**AWS RDS:** Configure automated backups

### Disaster Recovery

1. Document recovery procedures
2. Test restore process regularly
3. Keep backups in multiple regions
4. Monitor backup success/failure

## Performance Optimization

### Caching

- Enable Vercel edge caching
- Configure Redis caching
- Use CDN for static assets
- Implement API response caching

### Database Optimization

- Add indexes to frequently queried fields
- Use connection pooling
- Optimize slow queries
- Monitor database performance

## Troubleshooting

### Build Failures

- Check Node.js version compatibility
- Verify all dependencies are installed
- Check environment variables
- Review build logs for errors

### Runtime Errors

- Check environment variables in production
- Verify database connectivity
- Check Redis connection
- Review application logs

### Performance Issues

- Check Vercel Analytics
- Monitor database query performance
- Review CDN cache hit rate
- Check for memory leaks

## Scaling

### Vertical Scaling

- Upgrade database instance size
- Increase Redis memory
- Upgrade Vercel plan

### Horizontal Scaling

- Enable Vercel edge functions
- Configure load balancing
- Add read replicas for database
- Use Redis clustering

## Cost Optimization

### Vercel

- Use edge functions for compute
- Optimize bundle size
- Enable image optimization
- Use caching strategically

### Database

- Use connection pooling
- Optimize queries
- Archive old data
- Use appropriate instance size

### Storage

- Use lifecycle policies for S3
- Compress static assets
- Use CDN for delivery
- Clean up unused files

## Maintenance

### Regular Tasks

- Update dependencies monthly
- Review and apply security patches
- Monitor disk usage
- Review and optimize slow queries
- Test backup restoration

### Updates

- Test updates in staging first
- Use feature flags for major changes
- Schedule maintenance windows
- Communicate changes to users
