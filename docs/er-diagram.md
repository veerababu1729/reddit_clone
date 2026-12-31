# ER Diagram

This is how our database tables are connected. I made it with Mermaid.

```mermaid
erDiagram
    USER {
        int id PK
        string username
        string email
        string password
        datetime date_joined
    }

    COMMUNITY {
        int id PK
        string name
        string description
        int creator_id FK
        datetime created_at
    }

    POST {
        int id PK
        string title
        text content
        string image
        int author_id FK
        int community_id FK
        datetime created_at
        datetime updated_at
    }

    COMMENT {
        int id PK
        text content
        int author_id FK
        int post_id FK
        int parent_id FK
        datetime created_at
    }

    VOTE {
        int id PK
        int user_id FK
        int post_id FK
        int value
    }

    USER ||--o{ COMMUNITY : "creates"
    USER ||--o{ POST : "creates"
    USER ||--o{ COMMENT : "writes"
    COMMUNITY ||--o{ POST : "has"
    POST ||--o{ COMMENT : "has"
    COMMENT ||--o{ COMMENT : "replies to"
    USER ||--o{ VOTE : "gives"
    POST ||--o{ VOTE : "gets"
```

## What each table means

1. **User** - saves the users. username, email and password for login.

2. **Community** - saves communities (like subreddits). A community has a creator. That creator is the moderator.

3. **Post** - saves posts. A post belongs to one user (author) and one community.

4. **Comment** - saves comments. A comment belongs to a user and a post. The `parent_id` is used for replies. If `parent_id` is empty, it is a normal comment. If not, it is a reply to another comment.

5. **Vote** - saves upvotes and downvotes. `value` is 1 for upvote and -1 for downvote. One user can vote on a post only once.

## Relationships in simple words

- One user can create many communities
- One user can create many posts
- One community can have many posts
- One post can have many comments
- One comment can have many replies (using `parent_id`)
- One user can vote on many posts
- One post can get votes from many users
