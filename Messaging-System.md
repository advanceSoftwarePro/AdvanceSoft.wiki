

# **Messaging System📨💬**

The **Messaging System** enables users to communicate within the platform, featuring options like sending messages, viewing conversation history, marking messages as read, replying to messages, and messaging admins directly. This page outlines each API endpoint and describes its functionality and usage.

---

## **1. Sending Messages✉️**

### **Endpoint: Send Message**
- **Route**: `POST /messages/send`
- **Purpose📤**: Allows a user to send a message to another user by specifying the receiver’s email address.
- **Request Parameters**:
  - `receiver_email`: Email address of the message recipient.
  - `message_text`: The content of the message.
- **Example**:
  ```json
  {
    "receiver_email": "example@domain.com",
    "message_text": "Hello, how are you?"
  }
  ```
- **Response**: Returns a confirmation message that the message was sent successfully, along with the message details.

---

## **2. Viewing Message History🕰️**

### **Endpoint: Get Message History**
- **Route**: `GET /messages/history/:otherUserId`
- **Purpose👀**: Retrieves the conversation history between the current user and another specified user.
- **Route Parameters**:
  - `otherUserId`: The ID of the other user in the conversation.
- **Response**: Returns a list of messages exchanged between the two users, ordered by date.
- **Example**:
  ```json
  [
    {
      "sender_id": 1,
      "receiver_id": 2,
      "message_text": "Hello!",
      "SentAt": "2023-01-01T12:00:00Z"
    },
    {
      "sender_id": 2,
      "receiver_id": 1,
      "message_text": "Hi there!",
      "SentAt": "2023-01-01T12:01:00Z"
    }
  ]
  ```

---

## **3. Marking Messages as Read✅**

### **Endpoint: Mark as Read**
- **Route**: `PUT /messages/read/:messageId`
- **Purpose👁️**: Allows a user to mark a message as read. Only the recipient of the message can mark it as read.
- **Route Parameters**:
  - `messageId`: The ID of the message to be marked as read.
- **Response**: Confirms that the message has been marked as read and returns the updated message details.

---

## **4. Replying to Messages↩️**

### **Endpoint: Reply to a Message**
- **Route**: `POST /messages/reply/:messageId`
- **Purpose🗨️**: Allows a user to reply to an existing message, creating a threaded conversation.
- **Route Parameters**:
  - `messageId`: The ID of the original message being replied to.
- **Request Parameters**:
  - `message_text`: The content of the reply message.
- **Example**:
  ```json
  {
    "message_text": "Thanks for your message!"
  }
  ```
- **Response**: Returns a confirmation that the reply was sent successfully and includes the reply message details.

---

## **5. Sending Messages to Admin🛠️👨‍💼**

### **Endpoint: Send Message to Admin**
- **Route**: `POST /messages/send-to-admin`
- **Purpose📣**: Allows users to send a message directly to the platform’s admin. This feature is especially useful for **owners** who wish to request new categories for items they want to add to the platform.
- **Request Parameters**:
  - `message_text`: The content of the message directed to the admin.
- **Example**:
  ```json
  {
    "message_text": "I need a new category for a specific item I'm adding."
  }
  ```
- **Response**: Returns a confirmation that the message was sent to the admin successfully, along with the message details.

---

## **Database Structure🗃️**

The **Message** model structure is as follows:

- **MessageID**: Unique identifier for each message.
- **sender_id**: ID of the user sending the message.
- **receiver_id**: ID of the user receiving the message.
- **message_text**: The text content of the message.
- **SentAt**: Timestamp of when the message was sent.
- **is_read**: Boolean flag indicating whether the message has been read.
- **reply_to**: (Optional) ID of the message that this message is a reply to, enabling threaded conversations.

---

## **Error Handling🚫**

Each endpoint includes error handling to ensure clear responses in case of issues:

- **404 Not Found**: Returned if the recipient or specific message is not found.
- **400 Bad Request**: Returned if parameters are missing or invalid.
- **500 Server Error**: Returned if an unexpected error occurs on the server.

---

## **Examples💡**

### **Sending a Message✉️**
```json
POST /messages/send
{
  "receiver_email": "recipient@example.com",
  "message_text": "Hello, this is a test message!"
}
```

### **Getting Message History🕰️**
```json
GET /messages/history/2
```

### **Marking a Message as Read✅**
```json
PUT /messages/read/10
```

### **Replying to a Message↩️**
```json
POST /messages/reply/5
{
  "message_text": "Thanks for reaching out!"
}
```

### **Sending a Message to Admin👨‍💼**
```json
POST /messages/send-to-admin
{
  "message_text": "I need help with my order or adding a new category."
}
```
