# grooke

apps/api/

src/
├── server.ts
├── app.ts

├── config/
│   ├── env.ts
│   ├── prisma.ts
│   └── redis.ts

├── middleware/
│   ├── auth.ts
│   ├── errors.ts
│   └── rateLimit.ts

├── routes/
│   ├── auth.routes.ts
│   ├── chat.routes.ts
│   └── conversation.routes.ts

├── controllers/
│   ├── auth.controller.ts
│   ├── chat.controller.ts
│   └── conversation.controller.ts

├── services/
│   ├── auth.service.ts
│   ├── chat.service.ts
│   └── conversation.service.ts

├── utils/
│   ├── jwt.ts
│   └── tokenHash.ts

├── validators/
│   └── auth.validator.ts

├── types/
│   └── express.d.ts

prisma/
└── schema.prisma

Dockerfile
.env.example
package.json
tsconfig.json
