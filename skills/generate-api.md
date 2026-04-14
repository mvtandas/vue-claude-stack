# /generate-api

Generate a Nuxt server API route with TypeScript and validation.

## Usage
```
/generate-api users --methods "get, post"
/generate-api users/[id] --methods "get, put, delete"
```

## Instructions

1. Create files in `server/api/` directory:
   - `server/api/users.get.ts` for GET /api/users
   - `server/api/users.post.ts` for POST /api/users
   - `server/api/users/[id].get.ts` for GET /api/users/:id

2. Template:
```ts
import { defineEventHandler, readBody, getRouterParam, createError } from 'h3'
import { z } from 'zod'

const bodySchema = z.object({
  name: z.string().min(2),
  email: z.string().email(),
})

export default defineEventHandler(async (event) => {
  // For routes with params
  const id = getRouterParam(event, 'id')

  // For POST/PUT — validate body
  const body = await readBody(event)
  const parsed = bodySchema.safeParse(body)
  if (!parsed.success) {
    throw createError({
      statusCode: 400,
      message: parsed.error.issues.map(i => i.message).join(', '),
    })
  }

  // Implementation
  try {
    // ... db call or business logic
    return { success: true, data: result }
  } catch (error) {
    throw createError({
      statusCode: 500,
      message: 'Internal server error',
    })
  }
})
```

3. Rules:
   - One method per file (`users.get.ts`, `users.post.ts`)
   - Always validate input with Zod
   - Use `createError()` for error responses
   - Return typed responses
   - Use `getRouterParam()` for URL params
   - Use `getQuery()` for query params
