## 認証アルゴリズム
```mermaid
graph TD
    A["入力：リクエスト , JWT"]
    B{トークンが正しい}
    C{ユーザーが存在}
    D{"管理者<br>OR<br>信用レベル > n "}
    E[Create New Teacher]
    F[Save Teacher]
    G[Return Saved Teacher]
    H[Return Error: Invalid Token]
    I[Return Error: User Not Found]
    J[Return Error: No Permission]
    K[Return Error: Server Error]

    A --> B
    B -->|Yes| C
    B -->|No| H
    C -->|Yes| D
    C -->|No| I
    D -->|Yes| E
    D -->|No| J
    E --> F
    F --> G
    F --> K