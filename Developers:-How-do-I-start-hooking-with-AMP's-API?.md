### Prerequisites

In order to use the API you must first have atleast basic knowledge of how to send POST requests in the language of your choice, you will also need to have a valid login to the instance in which you wish to perform actions over the API on.

### Introduction

Using the AMP API is very simple and can be integrated with almost every language. API calls are made by sending a POST request containing JSON content to an endpoint URL that varies depending on what API action you want to perform. AMP helpfully provides a list of all possible API calls which can be found at `{YOUR PANEL URL HERE)/APIBrowser.html`

### Call Format

As mentioned above, all calls to the API are given in JSON format with the three main components of a call being the: node, SESSIONID, and params. In the API browser for each call listed down the side a node is also given. The SESSIONID can be found by calling the login method, which is discussed below. The params are optionally depending on what API method you wish to call, conveniently this is also listed in the API browser. 

### Starting

Before any actions using the API made you must first authenticate with it, this is done by calling the Login method. Navigate to your API Browser and you will notice down the left-hand side a list of all API calls. Scrolling down you will find the login method which displays all necessary information about how to make the call. 

The following is an example of a valid call to the API to perform the login action: `{"node":"API.Core.Login","username":"Bob","password":"IAmAFatChicken","token":"","rememberMe":"false"}' When creating calls there are two exceptions to the above-mentioned 'template'. In the above example you may notice there is no SESSIONID parameter, this is because the login method generates the session id **which must be passed with every other API call in order for it to perform it's job**. 

Now we have the data that has to be sent we need to know where to send it. For each API call the API browser will give you all the information you need to call that method. For example, to call the Login method you would send the request to `{YOUR PANEL URL}/API/Core/Login'. 


