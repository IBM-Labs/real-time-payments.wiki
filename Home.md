# Short Name

Create a real-time payments application

# Short Description
  Discover how to generate a real-time payments application which uses Financial Transaction Manager to interface with a real-time payments network

# Offering Type
Emerging Technologies

# Description
 This developer pattern demonstrates how to create web and phone applications that can access real-time payments through IBM’s Financial Transaction Manager (FTM) for Real-Time Payments service. We show you how to use those the Bluemix Finance services to create a real-time payments application. The services are integrated into a web interface that manages the user’s tokens and recipients using the Real-Time Payments service. When you create new users, they are automatically registered as participants in a non-production registry. You can link their emails or mobile numbers to their bank accounts; that way, they never have to share sensitive bank details to receive money. We use that email or mobile phone number as tokens to direct any payments they receive into their bank account. They’ll also receive an instant payment notification every time someone sends them money, usually through an SMS text message or e-mail. 

# Authors

* [Michael Hudson](https://www.linkedin.com/in/scarified/)

# Code

* https://github.com/IBM/real-time-payments


# Video

# Adding shortly


# Overview

A bank or financial institution that provides payment services would see major business value in helping their customers send and receive payments in real-time. Banks will be able to keep money on transactions that otherwise would have gone to 3rd party payment systems such as Venmo/Paypal.

This is a more-convenient way to send funds online and avoid sharing your banking information with a third-party service. Since existing options within bank apps only let you send money to people who have accounts with them, real-time payment technology could make future transfers much easier. Customers prefer not to set up new profiles or crowd up already-cluttered phones with more downloads.

The Real-Time Payments app that you’ll produce in this pattern lets you send and request payments using the Real-Time Payments service. The pattern shows you how to use Real-Time Payments to generate a robust, enterprise-grade payments application without having to have a direct connection to the network or to the underlying payment rails. It’s ideal for any developer who needs to understand real-time payments app development.

When you have completed this pattern, you will understand how to use the Real-Time Payments service to:

- Manage Participants, Tokens and Recipients
- Initiate Payments and Payment Requests.
- View transaction activity.

Note: The FTM APIs are real services hosted in Bluemix that you can test with. Other supporting systems such as the accounting system and network responses are simulated. So, some responses may differ from a full production system.



# Flow
1. The user logs into the Demo banking portal.
2. Email addresses and/or phone numbers can be linked to the user's accounts.
3. Recipients may be added, identified by their email addresses or phone numbers.
4. Send or request money.
5. The payments and payment requests are processed by IBM Financial Transaction Manager.

# Included components
* Real Time Payments


# Featured technologies
* node
* npm

# Blog(s)

# Links
- https://developer.ibm.com/finance/

