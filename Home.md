```markdown
# Welcome to the [Your Repository Name] Wiki! 🚀

## Introduction

This wiki serves as a comprehensive guide for using the ezuser package, designed to simplify user management in MERN stack projects. Whether you are a developer contributing to the project or a user seeking information on functionalities, you'll find useful resources here.

## Getting Started

### Installation

To get started with ezuser, install the package using npm:

```bash
npm install @nithin-sivakumar/ezuser
```

### Configuration

Set the MongoDB connection URL using the `.config()` method:

```javascript
const ezuser = require('@nithin-sivakumar/ezuser');

// Set MongoDB connection URL
ezuser.config('your-mongo-url');
```

## Package Functionalities

### Configuration

- **`.config(mongoUrl: string)`:**
  Set the MongoDB connection URL.

### Model Creation

- **`.createModel(name: string, schema: mongoose.Schema)`:**
  Create a mongoose model for a user with the specified name and schema.

### User Operations

- **`.create(userData: object): Promise<string>`:**
  Create a new user with the provided data.

- **`.updateUser(userId: string, updatedUserData: object): Promise<object>`:**
  Update user details.

- **`.deleteUser(userId: string): Promise<void>`:**
  Delete a user.

- **`.getUserById(userId: string): Promise<object>`:**
  Get a user by ID.

- **`.getAllUsers(): Promise<Array<object>>`:**
  Get all users.

### Additional Functionalities

- **User Validation:**
  - **`.validator(data: object): Promise<boolean>`:**
    Validate user data.

- **Strict User Creation:**
  - **`.createStrict(userData: object): Promise<string>`:**
    Create a user with strict validation.

- **Pagination:**
  - **`.getPaginated(pageNumber: number, pageSize: number): Promise<Array<object>>`:**
    Get users in a paginated manner.

- **Secure User Creation:**
  - **`.createSecure(userData: object): Promise<string>`:**
    Create a user with secure password handling.

- **Password Verification:**
  - **`.verifyPassword(password: string, hashedPassword: string): Promise<boolean>`:**
    Verify if a password is valid.

- **Active Users:**
  - **`.getActive(): Promise<Array<object>>`:**
    Get active users.

- **Soft Delete:**
  - **`.softDelete(userId: string): Promise<void>`:**
    Soft delete a user.

- **Custom Query:**
  - **`.getByQuery(query: object): Promise<Array<object>>`:**
    Get users based on a custom query.

### User Authentication

- **Email Login:**
  - **`.loginByEmail(email: string, password: string): Promise<object>`:**
    Authenticate a user by email.

- **Phone Login:**
  - **`.loginByPhone(phoneNumber: string, password: string): Promise<object>`:**
    Authenticate a user by phone.

- **Username Login:**
  - **`.loginByUsername(username: string, password: string): Promise<object>`:**
    Authenticate a user by username.

### Contribution

We welcome contributions! Check out the Contribution Guidelines on the README before getting started.

## License

This project is licensed under the MIT License - see the [LICENSE](https://github.com/nithin-sivakumar/ezuser?tab=MIT-1-ov-file) file for details.
```