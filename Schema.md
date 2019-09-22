# Database schema

## `users`
| column name | data type | details |
| --- | --- | --- |
| `id` | ObjectId | required: true, primary key |
| `username` | String | required: true |
| `password` | String | required: true |
| `coins` | Number | default: 0 |
| `date` | Date | default: Date.now |
- what is the relation with users and thier hats


## `scores`
| column name | data type | details |
| --- | --- | --- |
| `id` | ObjectId |	required: true, primary key |
| `username` |	String | required: true |
| `value` |	Number |	required: true |
| `date` |	Date |	required: true |

## `hats`
| column name | data type | details |
| --- | --- | --- |
| `id` | ObjectId | required: true, primary key |
| `cost` | Number | required: true |
| `name` | String | required: true |