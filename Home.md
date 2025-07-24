Welcome to the toast-api wiki!

# Introduction
Toast supports API's to interact with the database with json style interface

# Quick Start Guide
 
* Start [here](https://doc.toasttab.com) for a clean how to get started guide. 
* Create your API credentials for standard access. Integrations->Manage Credentials-> Create Standard API access with the required permissions and create. This will list the clientID you need, your API hostname and the clientSecret. You can see the secret just once, so be ready to save it in a safe spot!.
* Get access to postman, sign up for a free account [here](https://www.getpostman.com/).
* Example API section and postman collection. Download [here](https://doc.toasttab.com/doc/media/Toast_Postman_Collection.zip)

First install postman and play with it first to be familiar.

# Configuration data - config.json
<pre>
{
  "hostname": "https://ws-api.toasttab.com",
  "clientId": "<GetFromToast>",
  "clientSecret": "GetFromToast",
  "restaurantGuid": "GetFromToast"
} </pre>

* restaurantGuid - Can be found by simply asking the toast help and the AI will provide it. The hard way is Toast Account->Business Information-> Restaurant Location. 

# What problem did I want to solve?
I wanted to solve 2 things. Dynamically generate a takeout menu with newly updated prices and avoiding editing them every time price is changed or new menu items are added. Here is how i went about solving this in stages. Of course with my favorite AI assistant :-)
## Separate configuration data from code.
This is nice to not mix config data with code. This allows easy distribution, avoids code duplication. There are multiple approaches.
* config.json - just include it in your source to get the credentials.
* .env file - more flexible and you can simply let python pull these from environment variables.



