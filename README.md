# IDOR in content-get-list lets any author read all users’ unpublished drafts

## Summary


## Disclosure & Acknowledgment

A security advisory reporting this vulnerability was sent to the Bludit developers on November 11, 2026, following the project's [Security Policy](https://github.com/bludit/bludit/security).

However, I have not received any response or acknowledgment of my vulnerability report.

Proof:

![Evidence](evidence/image13.png)

## Walkthrough

First we connect to admin panel as admin:Passw0rd!

```
http://127.0.0.1:8090/admin/
```

![Image 1](evidence/image1.png)

Then we start by creating a user (the attacker in this case) with "Author" role:

```
user:Passw0rd!
```

![Image 2](evidence/image2.png)

![Image 3](evidence/image3.png)

Now create draft content as admin :

![Image 4](evidence/image4.png)

![Image 5](evidence/image5.png)

### IDOR 1 : Read other users unpublished drafts



Endpoint: GET /admin/ajax/content-get-list
Preconditions: logged in as author.


Original request in burp (admin cookie):

![Image 6](evidence/image6.png)

![Image 7](evidence/image7.png)

```
Connect as user:Passw0rd!
```

![Image 8](evidence/image8.png)

![Image 9](evidence/image9.png)

We can see that admin created a draft : 

![Image 10](evidence/image10.png)


Proof that we are connected as "user" (attacker)

![Image 11](evidence/image11.png)

Finally, send a GET request to : "/admin/ajax/content-get-list?draft=true&query=" with the user's cookie and observe the response:

![Image 12](evidence/image12.png)

