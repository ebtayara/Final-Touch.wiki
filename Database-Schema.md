## `users`

| column name                    | data type | details                   |
| ------------------------------ | --------- | ------------------------- |
| id                             | integer   | not null, primary key     |
| full_name                      | varchar    | not null,                 |
| username                       | varchar     | not null, unique                |
| email                          | varchar     | not null, unique |
| hashedPassword                 | varchar     | not null,                 |
| created_at                     | timestamp  | not null                  |
| updated_at                     | timestamp  | not null                  |

##### `associations`
* appointment = db.relationship("Appointment", back_populates="user")
* service = db.relationship("Service", back_populates="user")
* review = db.relationship("Review", back_populates="user")

## `appointments`

| column name                    | data type | details                   |
| ------------------------------ | --------- | ------------------------- |
| id                             | integer   | not null, primary key     |
| full_name                      | varchar    | not null,                 |
| email                          | varchar     | not null, unique |
| address                        | varchar     | |
| phone_number                   | integer     | |
| user_id                        | integer   | not null, foreign key     |
| created_at                     | timestamp  | not null                  |
| updated_at                     | timestamp  | not null                  |

##### `associations`
* user = db.relationship("User", back_populates="appointment")

## `services`

| column name                    | data type | details                   |
| ------------------------------ | --------- | ------------------------- |
| id                             | integer   | not null, primary key     |
| service_type                   | varchar     | not null     | 
| user_id                         | integer   | not null, foreign key     |
| created_at                     | timestamp  | not null                  |
| updated_at                     | timestamp  | not null                  |

##### `associations`
* user = db.relationship("User", back_populates="service")

## `reviews`

| column name                    | data type | details                   |
| ------------------------------ | --------- | ------------------------- |
| id                             | integer   | not null, primary key     |
| user_id                        | integer   | not null, foreign key     |
| text_field                     | varchar      | not null     |
| created_at                     | timestamp  | not null                  |
| updated_at                     | timestamp  | not null                  |

##### `associations`
* user = db.relationship("User", back_populates="review")