# Serving the Webpage

## Challenge

ThirdPlace is designed to be as decentralized as possible, allowing one instance to exist without necessarily being able to communicate with what would be a central server. Let's clarify what __instance__ means: in this document, an instance refers to a "network" (which can be a single machine) that can serve the client webpage, handle the service API backend (chatting and generally getting info to the client), and authorize the use and modification of user identifiers.

This approach also means that cloud providers such as S3/CloudFront are out of the question, as they are a central service provider. In other words, AWS could decide to stop serving the webpage if they wanted to. This project aims to be accessible from anywhere all the time.

This, of course, introduces a unique challenge in terms of serving the client webpage. How do we go from our url (i.e. https://www.thirdplace.com) to an instance to get a webpage from? At the advent of the internet, you just connected straight to an IP. Eventually [ICANN](https://www.icann.org/) emerged and managed registrars. These registrars act like a phonebook or map, from domain name (thirdplace.com) to an IP address that serve a webpage. Of course you can't have one system serve millions of people, so a router was introduced; from the url, we go to the registrar, which gives us an IP to our router, which then decides which steps to take afterwards. Then the cloud came along and you have things like CloudFront, which contributed to faster page delivery. However each of these steps introduces a centralized authority. You can't have your domain without ICANN. You can't service multiple regions or load balance without a router. And you can't have your content available instantaneously across the world without a cloud servicer. So how do we make our webpage available without these things?

## Proposed approach

Back when Bitcoin was gaining notoriety, you probably heard the words "decentralization" and "blockchain" a lot. And you probably asked, or at least wondered, what the heck that actually means. And no matter who explained it to you, it didn't make any damn sense because you couldn't tell why it mattered or what problem was really being solved. I'm here to tell you: _this_. This is the exact type of use case that can leverage decentralized blockchains to store and verify data. In this case, the protocol is ["InterPlanetary File System."](https://ipfs.tech/)

## Follow up challenge

With this approach we can decentrally serve the client webpage. But now the client has to figure out what server it's going to reach out to.