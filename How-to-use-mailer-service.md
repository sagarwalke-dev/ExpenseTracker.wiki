## step to use mailer service

### step1: import module 
`const Mail = require("./services/mailer");`

### step2: call method with proper param

`Mail.sendMail(userEmail, userName, subject, message);`

Params:

> userEmail: user email id where want to send mail

> userName: user name to append with a greeting message

> subject: mail subject

> message: mail body

NOTE: sendMail is not return anything.