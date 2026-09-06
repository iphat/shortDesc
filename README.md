# This is how Axios work

Axios POST syntax

The basic syntax is:

    axios.post(URL, DATA)

OR

   
     axios.post(
       URL,
       REQUEST_BODY,
      CONFIGURATION
    );    

    
   axios.post(
       ↓
    URL → "http://localhost:3000/api/auth/register"
       ↓
    DATA → { username, email, password },withCredentials, headers, timeout, etc.


So in my case:
    )


In short: axios.post(URL, data) sends "data" to the specified backend "URL"  

# In all 

GET     → axios.get(URL)

POST    → axios.post(URL, data)

PUT     → axios.put(URL, data)

PATCH   → axios.patch(URL, data)

DELETE  → axios.delete(URL)
