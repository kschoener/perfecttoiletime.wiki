  - Uses the JavaMail API
  - In order to send the email from an an anonymous gmail account we use the Java Secure Socket Extension (JSSE) to enable secure internet communication. The code can be found in the JSSEProvider file. 
  - The GMailSender.java file contains/accepts all the information that the app needs to login/send an email from our gmail account (which is perfecttoilettimeapp@gmail.com)
* The GMailSender function accepts 2 Strings for the gmail username/password along with the context of the activity and sets all the properties/information needed to login/send from gmail.
* The sendMail function actually sends the email out.
  - MailSenderActivity.java is the front end portion of sending the email. It allows the user to select a Building/Floor and the problem that he/she observed in that restroom at UB. Once the selections are made the user can press the button on this page to send the email anonymously from our gmail account. This is all done in AsyncTask to make sure there are no problems on the main thread.
 