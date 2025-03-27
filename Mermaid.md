```mermaid

erDiagram
    Material {
        string Work_Order_id
    }
    
    Work_Type {
        string Work_Order_id
    }
    
    Work_Order_Status {
        string Work_Order_id
    }
    
    Workflow {
        string Work_Order_id
    }
    
    User {
        string Notification_id
        string Asset_id
        string Work_Order_id
    }
    
    Location {
        string Asset_id
    }
    
    Document {
        string Asset_id
    }
    
    Work_Order {
        string User_id
        string Material_id
        string Work_Order_Status_id
        string Work_Type_id
        string Workflow_id
    }
    
    Notification {
        string User_id
    }
    
    Asset {
        string Location_id
        string Document_id
        string User_id
    }

    Material ||--o{ Work_Order : has
    Work_Type ||--o{ Work_Order : has
    Work_Order_Status ||--o{ Work_Order : has
    Workflow ||--o{ Work_Order : has
    User ||--o{ Work_Order : creates
    User ||--o{ Notification : receives
    User ||--o{ Asset : owns
    Location ||--o{ Asset : located_at
    Document ||--o{ Asset : describes
```