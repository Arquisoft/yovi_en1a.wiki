
# Wiki: JSON Web Token (JWT) in Game Y

This guide explains how we use JSON Web Tokens (JWT) for secure user authentication across our microservices.

## 1. What is a JWT?
A JSON Web Token is a compact, URL-safe means of representing claims to be transferred between two parties. In our case, it's used to prove to the server that a user is logged in.

A JWT consists of three parts separated by dots (`.`):
- **Header**: Type of token and hashing algorithm.
- **Payload**: The data (e.g., `userId`, `username`).
- **Signature**: Used to verify that the sender is who they say they are and to ensure the message wasn't changed.

## 2. The Login Flow (users-service)
When a user logs in, the `users-service` validates their credentials and generates a token.

**Code Reference ([users/users-service.js](file:///c:/Users/Donny/UNIOVI/ASW_Lab/users/users-service.js)):**
```javascript
app.post('/login', async (req, res) => {
  // ... database check and password verification ...
  
  // Generate JWT token
  const token = jwt.sign(
    { userId: user._id, username: user.username, email: user.email },
    JWT_SECRET,
    { expiresIn: '2h' }
  );

  res.status(200).json({
    message: `Login successful for ${user.username}`,
    token, // The client stores this token
    username: user.username
  });
});
```

The payload contains the `userId`, which is enough for other services to identify the user without needing to talk to the database again.

## 3. How Other APIs Use the Token (gameyapi)
Services like `gameyapi` rely on the JWT to identify the player for actions like saving a game result.

**Code Reference ([gameyapi/gamey-service.js](file:///c:/Users/Donny/UNIOVI/ASW_Lab/gameyapi/gamey-service.js)):**
```javascript
function getUserIdFromRequest(req) {
  const authHeader = req.headers.authorization;
  if (!authHeader || !authHeader.startsWith('Bearer ')) return null;
  try {
    const token = authHeader.split(' ')[1];
    const decoded = jwt.verify(token, JWT_SECRET); // Verification happens here
    return decoded.userId || null;
  } catch {
    return null;
  }
}
```

The `gameyapi` uses this helper in its routes (e.g., `/play/create`) to link a game session to a specific user.

## 4. Why the `JWT_SECRET` is Critical
The `JWT_SECRET` is the "key" to our application's security.
- **If you have the secret**: You can create ("sign") valid tokens for any user.
- **If the secret is leaked**: An attacker could impersonate any user.

### Local vs. Production
- **Local Development**: We use a local [.env](file:///c:/Users/Donny/UNIOVI/ASW_Lab/.env) file. It's perfectly fine to use a "test" secret here, as your local database is isolated.
- **Production**: We use a high-entropy random string generated specifically for the production environment.

## 5. Instructions for Developers

### Local Setup
Each developer should create their own [.env](file:///c:/Users/Donny/UNIOVI/ASW_Lab/.env) file in the root directory.
1. **Create the file**: Create a file named [.env](file:///c:/Users/Donny/UNIOVI/ASW_Lab/.env) in the root.
2. **Add the secret (Use your own secret key, following is just an example**:
   ```env
   JWT_SECRET=your_local_dev_secret_here
   ```
3. **Internal logic**: Our [docker-compose.yml](file:///c:/Users/Donny/UNIOVI/ASW_Lab/docker-compose.yml) passes this variable to all services. 
> [!NOTE]
> The [.gitignore](file:///c:/Users/Donny/UNIOVI/ASW_Lab/.gitignore) is configured to ignore `.env*` files, so your local secrets will never be committed.

### Deployment (GitHub Secrets)
In production, we don't use [.env](file:///c:/Users/Donny/UNIOVI/ASW_Lab/.env) files in the repository. Instead, we use **GitHub Repository Secrets**.

## 6. Verification
Login, play a game, and check MongoDB. If your `userId` appears in the `games` collection, the JWT flow is working correctly!
