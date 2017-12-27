## Users
| Name          |  Type         | 
| ------------- |:-------------:|
| id            | integer       | 
| email         | string        | 
| fname         | string        | 
| lname         | string        |
| image_url     | string        |
| host          | boolean       | 
| pwd_digest    | string        | 
| session_token | string        | 
| timestamp     | timestamp     |



## Houses
| Name          |  Type         | 
| ------------- |:-------------:|
| id            | integer       |
| host_id       | integer       |  
| title         | string        | 
| address       | string        |
| price         | integer       | 
| max_guests    | integer       |
| image_url     | string        |
| description   | varchar       |  
| beds          | integer       | 
| bathrooms     | integer       |
| bedrooms      | integer       |
| cancellation  | string        |
| minimum_stay  | integer       |
| kitchen       | boolean       |
| wifi          | boolean       |
| washer        | boolean       |
| dryer         | boolean       | 
| gym           | boolean       |
| hot_tub       | boolean       |
| timestamp     | timestamp     |


## Bookings
| Name          |  Type         | 
| ------------- |:-------------:|
| id            | integer       |
| renter_id     | integer       |
| house_id      | integer       |
| start_date    | date          |
| end_date      | date          |
| status        | string        |  
| status        | string        |
| timestamp     | timestamp     |


## Reviews
| Name          |  Type         | 
| ------------- |:-------------:|
| id            | integer       |
| booking_id    | integer       |
| title         | string        |
| body          | varchar       |
| rating        | number        |
| timestamp     | timestamp     |


## Pictures
| Name          |  Type         | 
| ------------- |:-------------:|
| id            | integer       |
| owner_id      | integer       |
| text          | string        |
| url           | string        |
| timestamp     | timestamp     |

