# CYNC

**Cycle-aware AI wellness platform.** CYNC turns menstrual cycle data, wearable signals, symptoms, and user goals into personalized daily actions for movement, nutrition, and mindfulness — helping users understand *what to do today*, not just what phase they're in.

This repository is a public architecture overview. The full application source is maintained in a private repo.

---

## Architecture

CYNC is a React Native / AWS monorepo with a dual-stack backend.

```
CYNC/
├── Front-End/             # React Native + Expo (Expo Router)
│   ├── app/                 # Screens
│   └── src/                 # Components, hooks, services, types
│
└── Back-End/              # AWS — dual-stack
    ├── amplify/             # Stack 1 — Amplify Core
    │   ├── auth/              # Cognito
    │   ├── data/              # GraphQL schema (AppSync)
    │   └── functions/         # Lambda source
    │
    └── cdk/                 # Stack 2 — CDK
        └── lib/               # ~70 Lambdas, SQS queues, EventBridge rules
```

### Why dual-stack

Amplify Gen 2 handles auth, data, and storage cleanly, but its function primitives don't cover the event-driven workloads CYNC needs (scheduled recommendation generation, wearable-data ingestion pipelines, conversational message orchestration). We run those on a separate CDK stack that shares the Lambda handler source with Amplify — one codebase, two deployment paths.

### Tech stack

- **Mobile:** React Native, Expo, Expo Router, TypeScript
- **Backend:** AWS Amplify Gen 2, AWS CDK, AppSync (GraphQL), Lambda, SQS, EventBridge, Cognito, S3, DynamoDB
- **Wearables ingestion:** Apple HealthKit, Google Fit
- **Infra:** SSM Parameter Store for per-env secrets, multi-environment deploys

---

## Product surface

- Personalized daily action recommendations across movement, nutrition, and mindfulness
- Cycle phase + wearable signal fusion
- Daily summaries and scheduling
- Conversational support layer
- Content library with curated articles and products per phase / goal

---

## Status

Active development. Full source and deployment details available on request.

**Contact:** suaz@mit.edu
