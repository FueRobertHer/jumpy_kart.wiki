# Database schema

## `users`
| column name | data type | details |
| --- | --- | --- |
| `id` | ObjectId | required: true, primary key |
| `username` | String | required: true |
| `password` | String | required: true |
| `coins` | Number | default: 0 |
| `date` | Date | default: Date.now |