# Comment Moderation System

Project developed for learning microservices in Java.

You must develop a system composed of two microservices that communicate synchronously via HTTP/REST using **Spring RestClient**.  
The system will be responsible for receiving user comments, validating them against forbidden words, and storing only the approved ones.

The system must allow:

- Create a new comment and send it for moderation.
- Retrieve details of an approved comment.
- List approved comments with pagination.

---

## 1. Microservice: CommentService

- Expose a REST API for creating and retrieving comments.
- Send new comments for moderation via synchronous POST using RestClient.
- Store only approved comments.

### Endpoints

- **POST /api/comments**
- **GET /api/comments/{id}**
- **GET /api/comments**

### Controller: CommentController

**POST /api/comments:**

- Creates a new comment.
- Receives: `CommentInput`
- Returns:
    - `201 Created` with `CommentOutput` if approved.
    - `422 Unprocessable Entity` with reason if rejected.

**GET /api/comments/{id}:**

- Returns `200 OK` with `CommentOutput` if found.
- Returns `404 Not Found` if not found.

**GET /api/comments:**

- Returns a paginated list of approved comments.
- Parameters: `page`, `size`.
- Response structure:

```json
{
  "page": 0,
  "size": 10,
  "totalElements": 45,
  "totalPages": 5,
  "content": [ /* list of CommentOutput */ ]
}
```

### DTOs

**CommentInput** – Model for creation:

```json
{
  "text": "string",
  "author": "string"
}
```

**CommentOutput** – Display model:

```json
{
  "id": "string", // UUID
  "text": "string",
  "author": "string",
  "createdAt": "2023-11-15T10:00:00Z"
}
```

---

### Integration with the ModerationService

The **CommentService** performs a POST call to `/api/moderate` of **ModerationService** with the body:

```json
{
  "text": "string",
  "commentId": "string" // UUID
}
```

Expected response:

```json
{
  "approved": true,
  "reason": "string"
}
```

### Validation Rules

- `id` must be UUID.
- Rejected comments are not stored.

### Technical Requirements

- Use **H2** for persistence.
- Configure a **5-second timeout** for calls to ModerationService.
- Use **RestClient** for synchronous communication.
- Handle appropriately:
    - General integration errors → `502 Bad Gateway`.
    - Timeout errors → `504 Gateway Timeout`.
    - Comment not found → `404 Not Found`.

---

## 2. Microservice: ModerationService

- Expose a REST endpoint for comment validation.
- Validate if the text contains forbidden words (fixed list).

### Endpoint

- **POST /api/moderate**

### Controller: ModerationController

**POST /api/moderate:**

- Checks whether the submitted text contains forbidden words.
- Receives: `ModerationInput`.
- Returns:
    - `200 OK` with `ModerationOutput` (approved or rejected).

### DTOs

**ModerationInput** – Request model:

```json
{
  "text": "string",
  "commentId": "string" // UUID
}
```

**ModerationOutput** – Result model:

```json
{
  "approved": true,
  "reason": "string"
}
```

### Validation Rules

- Fixed list of forbidden words in **ModerationService**:  
  `["ódio", "xingamento"]`

### Technical Requirements

- Keep the forbidden words list in memory.

---

## 3. Challenge Tasks

- Implement **CommentService** with:
    - REST endpoints.
    - Synchronous integration with ModerationService.
    - Persistence of approved comments.

- Implement **ModerationService** with:
    - POST `/api/moderate` endpoint.
    - Forbidden word validation.

- Configure **RestClient**:
    - Read timeout of 5 seconds.
    - Error handling.

- Ensure that:
    - HTTP responses follow the correct status codes.

- Test scenarios:
    - Valid comment.
    - Comment with forbidden words.
    - Moderation timeout.
    - Nonexistent comment lookup.

---

## Tips

- Log important operations.
- Choose the preferred implementation approach for RestClient.  
