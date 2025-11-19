Reflection Questions
After completing this activity, consider the following:

Why was it important to re-format the data from the Useless Facts API before sending it to your own client? What are the benefits of an API providing a clean, minimal response?

It is important o save resources like API Keys and processing power, space. to keep the requests efficient and concese. 


In the catch block, why is it better to send a generic error message to the client instead of the actual error object from axios?
The client won't understand the actual error anyway so there is no point to send that to the client also, it makes for a more userfriendly experience where the error is explained clearly and doesn't just look like something that hasn't been accounted for. 

How might you modify this application to get a fact in a different language if the external API supported it (e.g., with a query parameter like ?language=de)?
I would certain use a query paramater to modify the language the fact gets returned in. Alternatively a response interceptor could be used to translate the respoonse from the api, it would be a lot but it could be done.