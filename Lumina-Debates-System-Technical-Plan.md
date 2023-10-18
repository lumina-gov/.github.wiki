### GraphQL Schema

> This schema defines the types, inputs & outputs that the system will use as an interface to allow communication between the front-end of the website and the back-end server
> 

```graphql

type Thread {
    id: ID!
    title: String!
    description: String
    category: Category!
    comments: [Comment!]!
    trendingScore: Float # Calculated based on activity and ratings. Higher values indicate trending threads.
    createdAt: String!
    createdBy: User!
}

type Comment {
    id: ID!
    content: String!
    side: Side! # Either "SUPPORT" or "OPPOSITION"
    parent: Comment # If null, it's a top-level comment under the thread. Otherwise, it's a response to another comment.
    responses: [Comment!]!
    impactRating: Float! # Average of all ratings given to this comment
    createdAt: String!
    createdBy: User!
}

enum Side {
    SUPPORT
    OPPOSITION
}

enum Category {
    TECHNOLOGY
    ENVIRONMENT
    PHILOSOPHY
    # ... other categories
}

type Rating {
    id: ID!
    value: Int! # 0 to 4 scale
    ratedBy: User!
    comment: Comment!
}

type Notification {
    id: ID!
    type: NotificationType!
    content: String!
    relatedThread: Thread
    relatedComment: Comment
    createdAt: String!
    receivedBy: User!
}

enum NotificationType {
    THREAD_NOTIFICATION
    IMPACT_RATING_NOTIFICATION
    USER_ENGAGEMENT_NOTIFICATION
    SYSTEM_UPDATE
}

# Assuming the User type is defined elsewhere:
# type User {
#     id: ID!
#     name: String!
#     email: String!
#     # ... other user fields
# }

# Query and Mutation Definitions:

type Query {
    getThread(id: ID!): Thread
    getComments(threadId: ID!): [Comment!]
    getNotification(userId: ID!): [Notification!]
    # ... other queries
}

type Mutation {
    createThread(title: String!, description: String, category: Category!): Thread!
    addComment(threadId: ID!, content: String!, side: Side!, parentId: ID): Comment!
    rateComment(commentId: ID!, value: Int!): Rating!
    # ... other mutations
}

```