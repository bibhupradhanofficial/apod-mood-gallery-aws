# APOD Mood Gallery - AWS Architecture Diagram

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              USERS                                       │
│                         (Web Browsers)                                   │
└────────────────┬────────────────────────────────────┬───────────────────┘
                 │                                    │
                 │ HTTPS                              │ HTTPS
                 ▼                                    ▼
┌────────────────────────────────┐    ┌──────────────────────────────────┐
│      Amazon CloudFront         │    │      Amazon API Gateway          │
│         (CDN/Edge)             │    │      (REST API Endpoints)        │
└────────────────┬───────────────┘    └──────────────┬───────────────────┘
                 │                                    │
                 │                                    │
                 ▼                                    ▼
┌────────────────────────────────┐    ┌──────────────────────────────────┐
│      Amazon S3 Bucket          │    │      AWS Lambda Functions        │
│   (Static Website Hosting)     │    │  ┌────────────────────────────┐  │
│   - React App (HTML/JS/CSS)    │    │  │  1. APOD Fetcher           │  │
│   - Images & Assets            │    │  │  2. Image Analyzer         │  │
└────────────────────────────────┘    │  │  3. Recommendation Engine  │  │
                                      │  │  4. Collection Manager     │  │
                                      │  └────────────────────────────┘  │
                                      └──────────────┬───────────────────┘
                                                     │
                        ┌────────────────────────────┼────────────────────┐
                        │                            │                    │
                        ▼                            ▼                    ▼
        ┌───────────────────────┐  ┌────────────────────────┐  ┌─────────────────┐
        │   AI/ML Services      │  │   Data Storage         │  │  External APIs  │
        │ ┌──────────────────┐  │  │ ┌──────────────────┐   │  │ ┌─────────────┐ │
        │ │ Amazon           │  │  │ │ Amazon S3        │   │  │ │ NASA APOD   │ │
        │ │ Rekognition      │  │  │ │ (Image Cache)    │   │  │ │ API         │ │
        │ └──────────────────┘  │  │ └──────────────────┘   │  │ └─────────────┘ │
        │ ┌──────────────────┐  │  │ ┌──────────────────┐   │  │                 │
        │ │ Amazon           │  │  │ │ Amazon DynamoDB  │   │  │                 │
        │ │ SageMaker        │  │  │ │ (Metadata Store) │   │  │                 │
        │ │ (Mood Model)     │  │  │ └──────────────────┘   │  │                 │
        │ └──────────────────┘  │  │ ┌──────────────────┐   │  │                 │
        │ ┌──────────────────┐  │  │ │ Amazon           │   │  │                 │  
        │ │ Amazon           │  │  │ │ ElastiCache      │   │  │                 │
        │ │ Translate        │  │  │ │ (Redis Cache)    │   │  │                 │
        │ │ (Multilingual)   │  │  │ └──────────────────┘   │  │                 │
        │ └──────────────────┘  │  └────────────────────────┘  └─────────────────┘
        └───────────────────────┘
```

## Component Details

### Frontend Layer
- **Amazon CloudFront**: Global CDN for fast content delivery
- **Amazon S3**: Static website hosting for React application
  - HTML, CSS, JavaScript files
  - Static assets and images

### API Layer
- **Amazon API Gateway**: RESTful API endpoints
  - `/apod` - Fetch APOD data
  - `/analyze` - Image analysis
  - `/recommend` - Personalized recommendations
  - `/collections` - Collection management

### Compute Layer (AWS Lambda)
1. **APOD Fetcher Function**
   - Fetches data from NASA APOD API
   - Caches images in S3
   - Stores metadata in DynamoDB

2. **Image Analyzer Function**
   - Analyzes images using Rekognition
   - Runs custom mood classification model (SageMaker)
   - Extracts color palettes and features
   - Caches results in ElastiCache
 
3. **Recommendation Engine Function**
   - Generates personalized recommendations
   - Uses preference learning algorithm
   - Queries DynamoDB for user history

4. **Collection Manager Function**
   - Creates and manages collections
   - Generates shareable URLs
   - Exports to PDF/ZIP

### AI/ML Services
- **Amazon Rekognition**: Image classification and object detection
- **Amazon SageMaker**: Custom mood classification model
- **Amazon Translate**: Multilingual support (for Indian languages)

### Data Storage
- **Amazon S3 (Images)**: Cached APOD images
- **Amazon DynamoDB**: 
  - APOD metadata
  - User preferences
  - Collections
  - Analysis results
- **Amazon ElastiCache (Redis)**: 
  - Session cache
  - Analysis result cache
  - API response cache

### External Services
- **NASA APOD API**: Source of astronomy images

## Data Flow

### 1. User Browses Gallery
```
User → CloudFront → S3 (React App) → Browser
User → API Gateway → Lambda (APOD Fetcher) → NASA API
Lambda → S3 (Cache Images) → CloudFront → User
Lambda → DynamoDB (Store Metadata)
```

### 2. Image Analysis
```
User → API Gateway → Lambda (Analyzer)
Lambda → Rekognition (Classify Image)
Lambda → SageMaker (Mood Classification)
Lambda → DynamoDB (Store Results)
Lambda → ElastiCache (Cache Results)
Lambda → User (Return Analysis)
```

### 3. Personalized Recommendations
```
User → API Gateway → Lambda (Recommend)
Lambda → DynamoDB (Get User History)
Lambda → ElastiCache (Get Cached Scores)
Lambda → User (Return Recommendations)
```

## AWS Services Summary

| Service | Purpose | Estimated Cost |
|---------|---------|----------------|
| CloudFront | CDN | ~$5-20/month |
| S3 | Storage | ~$1-5/month |
| API Gateway | API Management | ~$3-10/month |
| Lambda | Serverless Compute | ~$5-20/month |
| DynamoDB | NoSQL Database | ~$5-15/month |
| ElastiCache | Redis Cache | ~$15-50/month |
| Rekognition | Image Analysis | ~$10-30/month |
| SageMaker | ML Model Hosting | ~$50-200/month |
| Translate | Translation | ~$5-15/month |

**Total Estimated Cost**: $99-365/month (depending on usage)

## Scalability Features

- **Auto-scaling**: Lambda functions scale automatically
- **Global Distribution**: CloudFront edge locations worldwide
- **Caching**: Multi-tier caching (CloudFront, ElastiCache, DynamoDB)
- **Serverless**: No server management required
- **High Availability**: Multi-AZ deployment for databases

## Security Features

- **HTTPS Only**: All traffic encrypted
- **IAM Roles**: Least privilege access
- **API Keys**: Protected NASA API key in Lambda environment
- **VPC**: Lambda functions in private VPC
- **Encryption**: Data encrypted at rest (S3, DynamoDB)

## Monitoring & Logging

- **CloudWatch Logs**: Lambda function logs
- **CloudWatch Metrics**: Performance monitoring
- **X-Ray**: Distributed tracing
- **CloudTrail**: API audit logs

## Deployment

- **Infrastructure as Code**: AWS CDK or CloudFormation
- **CI/CD**: AWS CodePipeline + CodeBuild
- **Blue/Green Deployment**: Lambda aliases and versions
- **Rollback**: Automated rollback on errors
