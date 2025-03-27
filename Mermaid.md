```mermaid

erDiagram
    Material ||--o{ Work_Order : "uses"
    Work_Type ||--o{ Work_Order : "categorizes"
    Work_Order_Status ||--o{ Work_Order : "has"
    Workflow ||--o{ Work_Order : "follows"
    User ||--o{ Work_Order : "creates"
    User ||--o{ Notification : "receives"
    Location ||--o{ Asset : "hosts"
    Document ||--o{ Asset : "references"
    
    Material {
        int id
        string name
        string part_number
        string manufacturer
        string supplier
        int stock_quantity
        string unit_of_measure
        string storage_location
        datetime CreatedAt
        datetime UpdatedAt
    }
    
    Work_Type {
        int id
        string name
        string description
        datetime CreatedAt
        datetime UpdatedAt
    }
    
    Work_Order_Status {
        int id
        string name
        datetime CreatedAt
        datetime UpdatedAt
    }
    
    Workflow {
        int id
        string process_id
        string name
        string current_step
        string step_history
        datetime CreatedAt
        datetime UpdatedAt
    }
    
    User {
        int id
        string first_name
        string last_name
        string username
        string password_hash
        string role
        string contact_info
        datetime CreatedAt
        datetime UpdatedAt
    }
    
    Work_Order {
        int id
        int User_csv_id
        int Work_Order_Status_id
        int Work_Type_id
        int Workflow_csv_id
        string task_name
        string work_description
        int priority
        int status_id
        datetime creation_date
        datetime start_date
        datetime planned_completion_date
        datetime actual_completion_date
        int assigned_user_id
        int related_asset_id
        string materials
        datetime CreatedAt
        datetime UpdatedAt
    }
    
    Notification {
        int id
        int User_csv_id
        string message_text
        datetime creation_date
        int user_id
        datetime CreatedAt
        datetime UpdatedAt
    }
    
    Location {
        int id
        string name
        string address
        float latitude
        float longitude
        datetime CreatedAt
        datetime UpdatedAt
    }
    
    Asset {
        int id
        int Location_csv_id
        int User_csv_id
        string name
        string category
        string description
        int location_id
        string responsible_user
        string commissioning_status
        string current_state
        string maintenance_history
        int related_document_id
        datetime CreatedAt
        datetime UpdatedAt
    }
    
    Document {
        int id
        string name
        string file_type
        datetime creation_date
        datetime UpdatedAt
    }
```