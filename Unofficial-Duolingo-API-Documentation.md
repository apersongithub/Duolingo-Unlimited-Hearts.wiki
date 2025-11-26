# Unofficial Duolingo API Documentation

## 1. Service Base URLs
> [!IMPORTANT]
> Authentication usually requires a JWT (JSON Web Token) in the `Authorization` header:  
> `Authorization: Bearer <token>`.

The application communicates with several distinct microservices to handle different aspects of the platform:

- **Monolith (Main API)**  
  `https://www.duolingo.com`  
  Often versioned as `/2023-05-23` or `/2017-06-30` or `/api/1 (LEGACY)`.

- **Friends / Social**  
  `https://www.duolingo.com/2017-06-30/friends`

- **Leaderboards**  
  `https://duolingo-leaderboards-prod.duolingo.com`

- **Goals / Quests**  
  `https://goals-api.duolingo.com`

- **Stories**  
  `https://stories.duolingo.com`

- **Schools**  
  `https://schools.duolingo.com/api/2`

- **Dictionary**  
  `https://d2.duolingo.com`

---

## 2. Authentication & User Management

**Base URL:** `https://www.duolingo.com/2023-05-23` (unless noted)

### Login

Authenticates a user and retrieves the JWT.

- **Endpoint:** `POST /login`  
- **Payload:**

```json
{
  "identifier": "email_or_username",
  "password": "raw_password",
  "distinctId": "unique_device_or_browser_id"
}
```

---

### Create User

Registers a new account.

- **Endpoint:** `POST /users`  
- **Payload:**

```json
{
  "username": "...",
  "password": "...",
  "email": "...",
  "distinctId": "..."
}
```

---

### Get User Details

Fetches detailed profile information.

This endpoint supports **field masking** via the `fields` query parameter to reduce payload size.

- **Endpoint:** `GET /users/{userId}`  
- **Query Parameters:**
  - `fields`: Comma-separated list of fields (e.g. `users{id},courses,totalXp,streak`).

**Common fields include:**

- `courses`
- `currentCourse`
- `fromLanguage`
- `learningLanguage`
- `gemsConfig`
- `streak`
- `totalXp`
- `username`
- `picture`
- `roles`
- `privacySettings`
- `plusDiscounts`

---

### Update User

Updates user settings or current course.

- **Endpoint:** `PATCH /users/{userId}`  
- **Payload:** Partial object of fields to update:

```json
{
  "learningLanguage": "es",
  "fromLanguage": "en",
  "currentCourseId": "..."
}
```

---

### Search Users

Find users by email or username.

- **Endpoint:** `GET /users`  
- **Query Parameters:**
  - `username`: Search string for username.
  - `email`: Search string for email.
  - `fields`: Optional, e.g. `users{id}`.

---

### Get XP Summaries

Retrieves XP history (often used for graphs).

- **Endpoint:** `GET /users/{userId}/xp_summaries`  
- **Query Parameters:**
  - `startDate`: ISO date string (e.g. `2023-01-01`).

---

### Check Password Strength

- **Endpoint:** `POST /password-quality/check`  
- **Payload:**

```json
{
  "password": "...",
  "uiLanguage": "en"
}
```

---

## 3. Learning & Sessions (The "Game" Loop)

**Base URL:** `https://www.duolingo.com/2023-05-23`

### Create Session

Starts a new lesson, practice, or story.

- **Endpoint:** `POST /sessions`  
- **Payload:**

```json
{
  "fromLanguage": "en",
  "learningLanguage": "es",
  "challengeTypes": ["assist", "translate", "listen"],
  "type": "LESSON", // or "GLOBAL_PRACTICE", "LEVEL_REVIEW", "STORY"
  "levelIndex": 0,
  "skillId": "..."   // Required for specific skills
}
```

---

### Submit Session

Submits the results of a finished session to grade it and award XP.

- **Endpoint:** `PUT /sessions/{sessionId}`  
- **Headers:**
  - `Idempotency-Key: {sessionId}`  
- **Payload:** The complete session object, including challenges with added `userGuess` or `results`.

---

## 4. Shop & Inventory

**Base URL:** `https://www.duolingo.com/2023-05-23`

### Get Shop Items

Retrieves available items for purchase.

- **Endpoint:** `GET /shop-items`

---

### Purchase Item

Buys an item using virtual currency (Gems/Lingots).

- **Endpoint:** `POST /users/{userId}/shop-items`  
- **Payload:**

```json
{
  "itemName": "streak_freeze",
  "learningLanguage": "es"
}
```

---

### Get User Inventory

- **Endpoint:** `GET /users/{userId}`  
- **Query:** Use `fields=inventory` to restrict the response.

---

### Get Subscription Catalog

Retrieves subscription plans (Super/Max).

- **Endpoint:** `GET /users/{userId}/subscription-catalog`  
- **Query Parameters:**
  - `billingCountryCode`: e.g. `US`
  - `vendor`: e.g. `VENDOR_STRIPE`

---

## 5. Friends & Social

**Base URL:** `https://www.duolingo.com/2017-06-30/friends`

### Get Feed

Retrieves the social feed (friend updates).

- **Endpoint:** `GET /users/{userId}/feed/v2`  
- **Query Parameters:**
  - `uiLanguage`: e.g. `en`

---

### Follow User

- **Endpoint:** `POST /users/{userId}/follow/{targetUserId}`

### Unfollow User

- **Endpoint:** `DELETE /users/{userId}/follow/{targetUserId}`

---

### Search for Users (Social)

- **Endpoint:** `GET /users`  
- **Query Parameters:**
  - `q`: Search query.
  - `pageSize`: Number of results.

---

### Get Followers / Following

- **Get Followers:**  
  `GET /users/{userId}/followers`

- **Get Following:**  
  `GET /users/{userId}/following`

---

## 6. Leaderboards

**Base URL:** `https://duolingo-leaderboards-prod.duolingo.com`

### Get Leaderboard Status

Retrieves current league standing.

- **Endpoint:** `GET /leaderboards/{leaderboardId}/users/{userId}`  
- **Query Parameters:**
  - `client_unlocked`: `true` / `false`
  - `get_reactions`: `true`

---

### Join Leaderboard

Puts the user into a cohort for the week.

- **Endpoint:** `POST /leaderboards/{leaderboardId}/users/{userId}`

---

## 7. Goals & Quests

**Base URL:** `https://goals-api.duolingo.com`

### Get Quests

Retrieves daily and friends quests.

- **Endpoint:** `GET /users/{userId}/quests`

---

### Update Progress

Batch updates progress towards quests.

- **Endpoint:** `POST /users/{userId}/progress/batch`  
- **Payload:**

```json
{
  "metric_updates": [
    { "metric": "XP", "quantity": 15 }
  ],
  "timezone": "America/New_York"
}
```

---

## 8. Stories

**Base URL:** `https://stories.duolingo.com`

### Get Story

Retrieves content for a specific story.

- **Endpoint:** `GET /api2/stories/{storyId}`  
- **Query Parameters:**
  - `supportedElements`: List of supported UI elements.
  - `mode`: `READ` or `LISTEN`.

---

### Complete Story

- **Endpoint:** `POST /api2/stories/{storyId}/complete`

---

## 9. Configuration & Metadata

**Base URL:** `https://www.duolingo.com/api/1` (Legacy)

### List Courses

Returns a list of all available courses and their learner counts.

- **Endpoint:** `GET /courses/list`  
- **Response:** Array of course objects containing `from_language_id`, `learning_language_id`, `num_learners`, etc.

---

### Get Course Info

- **Endpoint:** `GET /courses/{learningLanguage}/{fromLanguage}/show`

---

### Language Tokens

Retrieves language-specific tokens (likely for grading or parsing).

- **Endpoint:** `GET /get_language_tokens`  
- **Query Parameters:**
  - `language`: e.g. `es`