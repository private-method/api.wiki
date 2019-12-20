## Authentication
Currently, we just provided authentication via Google.

- URL

  /api/v1/auth/google

- Method

  `POST`

- URL Params

  None

- Data Params
  
  ```json
  {
     "email": "pquest@gmail.com",
     "image_url": "http://image.url"
  }
  ```

- Success Response
 
  ```json
  {
     "jwt_token": "this_is_secret_token"
  }
  ```

- Error Response
  
  | Status  | Message |
  | ------------- | ------------- |
  | 422  | Credentials was invalid  |
  