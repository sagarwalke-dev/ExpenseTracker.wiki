# In-detail crud operation.
### In userController.js file, I've written the method for storing the user data in DATABASE.
And this method is user the name of "**addContactData**".

# In- Route directory
### In userRouter.js file, I've written the end-point for the contact page. I've used the "**post**" method to secure the user data

# End-Point:
### Here, the end-point for the contact page is "**/submitContact**"
## what are the fields I've taken in the DATABASE:
### userName : To store the name of user 🥰 
### userNumber : To store the Number of user ☎️ 
### userMailId : To store the Mail-Id of user 📬 
### userDescription : To store message  ✍️ 
### date : It'll automatically store no need to write 📅 

#How to use the This End-point in postman:
## step-1
### first you need to select "**POST**" method
## step-2
### In the url you need to type as it as _http://localhost:5000/submitContact_
## step-3
### select "**BODY**" and Type as "**JSON**"
## step-4
### In the text-box, you have to write like this 
{
    "uName":"venky",
    "uNumber":123,
    "uMailId":"venky@gmail.com",
    "uDescription":"hiiiiii"
    }

#step-5 
# HIT the response

##you'll get the status code along with the response

#Thank you 👍 



 
 
