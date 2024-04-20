# Use Case Diagrams

## 1.1 Registration and Authentication Diagram

Below is the use case diagram for the Registration and Authentication process:

```mermaid
flowchart TB
    SignUp[Sign Up - Users provide name, username, email, and password to create an account.]
    SignUpValidations[Validate Sign Up - System validates input data for correctness and uniqueness.]
    Login[Login - Users log in using their username/email and password.]
    LoginValidations[Validate Login - System checks credentials against stored data.]
    AccessFeed[Access Feed - User accesses their content feed after successful login.]
    
    SignUp --> SignUpValidations --> Login
    Login --> LoginValidations --> AccessFeed

    User --> SignUp
    User --> Login

    style User fill:#666,stroke:#fff,stroke-width:2px,color:#fff
    style SignUp fill:#333,stroke:#fff,stroke-width:1px,color:#fff
    style SignUpValidations fill:#444,stroke:#fff,stroke-width:1px,color:#fff
    style Login fill:#333,stroke:#fff,stroke-width:1px,color:#fff
    style LoginValidations fill:#444,stroke:#fff,stroke-width:1px,color:#fff
    style AccessFeed fill:#555,stroke:#fff,stroke-width:1px,color:#fff
