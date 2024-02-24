# What's this Authentication Token?

As you might already know, Unit Shahar, the creators of DohOne likes to work with Microsoft Azure for all of their authentication workflow, which means that your IDF account if you didn't notice is a Microsoft 365 account.  
Sooooo.......  
To validate ourselves against any of the apps Shahar creates, we are gonna need to sign in to Microsoft and then Microsoft will generate us an authentication token that our browser will take and use to validate against Shahar, in the backend they will take this Authentication Token given to them, and validate its authenticity with Microsoft to make sure it wasn't tempered and to make sure we validated against Microsoft correctly.

What We want is the Authentication Token given By Microsoft to our browser to forward to one.prat and create a session cookie for us, we need to stop the communication in the middle and save this Authentication Token so we can use it to generate cookies ourselves.

# Why We Need It?

Whenever the Automation tries to access one.prat, it takes the Authentication Token and uses it to generate a cookie for one.prat, so it can work with it and send it web requests impersonating the user, the automation generates a new cookie every time, so it saves the Authentication Token in its Database for future uses, (also known as whenever you program the automation to run with crontab).

# The Automatic Way - *Currently Unsupported*

The AutoDohOne tool can generate and catch this Authentication Token Automatically, Just use the following command:  
`python3 SendDohOne.py --GenerateAuthToken --ID "<ID>" --Pass "<IDF PASS>"`  
And if you want to automatically insert the AuthToken to the profile,  
Add `--SetAuthToken` to the end of the command.

# The Manual Way

If you want to generate and catch the authentication token manually, you can with any browser proxy tool and some patience, My suggestion, use BurpSuite.  

Open The BurpSuite Browser and set Intercept to **OFF**, there are preparations before we start intercepting, go to proxy settings, enable intercept responses, and clear all filters to intercept all of them.

Navigate to [`https://one.prat.idf.il/login`](https://one.prat.idf.il/login), if you are connected then log out and clear all cookies from Microsoft and one.prat.  
Now start the login process normally right until you get to entering the SMS/Authenticator Code if you have 2FA enabled, or a password even if you don't have 2FA (fucking noob).  

Start the intercept and continue normally, forwarding each request and response and checking if they are a `GET /api/account/login HTTP/2` request to `one.prat.idf.il` containing the header `Authorization:` with 1356 Characters of information.
The entire request should look like the following:  
(I Deleted the Actual Information obviously)  
```
GET /api/account/login HTTP/2
Host: one.prat.idf.il
Cookie: BIGipServerMFT-One-Frontends=<COOKIESSSSSSSSSSSSS>; visid_incap_2025883=<COOKIESSSSSSSSSSSSS>; nlbi_2025883=<COOKIESSSSSSSSSSSSS>; incap_ses_1255_2025883=<COOKIESSSSSSSSSSSSS>
Sec-Ch-Ua: "Chromium";v="121", "Not A(Brand";v="99"
Pragma: no-cache
Sec-Ch-Ua-Mobile: ?0
Authorization: eyJ0eXAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/121.0.6167.160 Safari/537.36
Access-Control-Allow-Origin: *
Accept: application/json, text/plain, */*
Crossdomain: true
Sec-Ch-Ua-Platform: "Windows"
Sec-Fetch-Site: same-origin
Sec-Fetch-Mode: cors
Sec-Fetch-Dest: empty
Referer: https://one.prat.idf.il/login
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,en;q=0.9
Priority: u=1, i
```

But keep in mind that you will only see this once in a `GET` request, so if you miss it start from the beginning, and know that you Microsoft Authentication Token will always start with `eyJ0eXAiOiJKV1QiLCJhbGciOiJSUzI1NiIsImtpZCI6ImtXYmthYTZxczh3c1RuQndpaU5ZT2hIYm5BdyJ9`

# How To Use The Authentication Token

When you acquire your AuthToken, use it as the following:  
`python3 SendDohOne.py --SetAuthToken --ID <ID> --AuthToken "<YOUR AUTH TOKEN>"`