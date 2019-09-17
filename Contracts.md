Registration (post)
Request: `firstName, lastName, email, password, confirmPassword`
Response: 
Everything's okay: `token (username)`
Something's wrong: `object with errors (name, status, message)`

`{`
`name,`
`status, `
`message`
`}`

Authorization (post)
Request: `email, password`
Response: 
Everything's okay: `token (username)`
Something's wrong: `object with errors (name, status, message)`

Profile (post)
Request: -
Response:
Everything's okay: -
Something's wrong: `object with errors (name, status, message)`

Profile (get)
Request: -
Response:
Everything's okay: -
Something's wrong: `object with errors (name, status, message)`

Profile (put)
Request: -
Response:
Everything's okay: -
Something's wrong: `object with errors (name, status, message)`

Profile (delete)
Request: -
Response:
Everything's okay: -
Something's wrong: `object with errors (name, status, message)`


BaseResponce

`{`<br>
   `status: Number,`
   `statusMessage: String - decode the status code and get information from the status messages Object`
   `message: String - explain the event in this case,`
   `data: Object - a payload of the response.`
`}`