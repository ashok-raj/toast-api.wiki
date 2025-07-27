Welcome to the toast-api wiki!

# Introduction
Toast supports API's to interact with the database with json style interface

# Quick Start Guide
 
* Start [here](https://doc.toasttab.com) for a clean how to get started guide. 
* Create your API credentials for standard access. Integrations->Manage Credentials-> Create Standard API access with the required permissions and create. This will list the clientID you need, your API hostname and the clientSecret. You can see the secret just once, so be ready to save it in a safe spot!.
* Get access to postman, sign up for a free account [here](https://www.getpostman.com/).
* Example API section and postman collection. Download [here](https://doc.toasttab.com/doc/media/Toast_Postman_Collection.zip)

First install postman and play with it first to be familiar.

# Configuration data - .env
When storing files in git, its unsafe to include secure information in repositories in case you share them with others.
Have a file ".env" in your python script location and use that instead to allow other scripts to use the credentials.

## How to consume this configuration data in python scripts?
Install the following.
<pre>
# sudo apt-get install python3-dotenv

OR

#pip install dotenv 

#cat .env
# Toast Tab API Configuration
TOAST_HOSTNAME=https://ws-api.toasttab.com
TOAST_CLIENT_ID=Your Client ID
TOAST_CLIENT_SECRET=Your Client Secret
TOAST_RESTAURANT_GUID=Your Restaurant Guid
</pre>

* TOAST_HOSTNAME and TOAST_CLIENT_ID can be found from your API credentials area in toast web
* restaurantGuid - Can be found by simply asking the toast help and the AI will provide it. The hard way is Toast Account->Business Information-> Restaurant Location. 

# What problem did I want to solve?
I wanted to solve 2 things. 
* Generate the menu list from the toast web
* Print the menu in my preferred order of menu groups in text, PDF and a concise web format in html

And I went to work with my favorite work horses, **ChatGPT**, **Cursor.ai** and Microsoft **copilot**


