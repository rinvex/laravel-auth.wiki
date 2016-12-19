## Table Of Contents

- [Features](#features)
- [Authentication and Authorization](#authentication-and-authorization)
- [A Sense Of Security](#a-sense-of-security)
- [Role Based Access Control](#role-based-access-control)

## Features

- **Default Laravel API**
- Multiple login columns
- Single/Multiple sessions
- Create Users, Roles, Abilities
- Request password reset via email
- Grant/Revoke Abilities to Users/Roles
- Assign/Remove Roles to Users (multiple roles allowed)
- Request phone verification via SMS or automated phone call
- Alert messages with every completed action (success/warning/failure)
- Listen to any triggered events at any process (with almost 65+ raised events)
- Complete Solution out of the box, views, routes, controllers, migrations, ..etc
- Use any of [Google Authenticator](https://m.google.com/authenticator), [Duo Mobile](http://guide.duosecurity.com/), [Authy](https://www.authy.com/), or [Windows Phone Authenticator](https://www.windowsphone.com/en-us/store/app/authenticator/e7994dbc-2336-4950-91ba-ca22d653759b) for Two-Factor TOTP Authentication
- Social login using Facebook, Google, Twitter, LinkedIn, Github, Bitbucket
- Automatically logout user if his session has been tampered
- Customizable table database table and model names
- Database stored role based access control
- Uses Laravel 5.3 Notifications System
- Registration
    - Require email verification
    - Enable/Disable registrations
    - Set default role for new registrations
    - Moderate new registrations
- Authentication
    - Login throttling
    - Two-Factor Authentication
    - Simple registration process
    - Login using username or email
    - Social Authentication via Socialite
    - Time-based One-time Password Authentication
    - Uses default Laravel authentication mechanisms
    - SMS based Two-Factor Authentication via Authy/Twilio
- Authorization
    - Role Based Access Control (RBAC)
    - Assign Abilities to Roles and/or Users
    - Uses default Laravel Abilities & Gate authorization
    - Restrict access for certain areas to specific roles/users/abilities
- Verification
    - Email Verification through email message
    - Phone Verification through SMS or automated phone call
- Email Notifications
    - Send welcome email after registration
    - Send success email after verification
    - Send notification email after lockout
- User Profile
    - Manage account active sessions through persistence management console
    - Manage profile data (first name, middle name, last name, username, email, country, phone, ..etc)

## Authentication and Authorization

The process of authorization is distinct from that of authentication. Whereas authentication is the process of verifying that "you are who you say you are", authorization is the process of verifying that "you are permitted to do what you are trying to do". Authorization thus presupposes authentication.

For example when someone tries to log on a system, they are usually first requested to identify themselves with a login name and support that with a password. Afterwards, this combination is checked against an existing login-password validity record to check if the combination is authentic. If so, the user becomes authenticated (i.e. the identification he supplied in step 1 is valid, or authentic). Finally, a set of pre-defined abilities and restrictions for that particular login name is assigned to this user, which completes the final step, authorization. Even though authorization cannot occur without authentication, the former term is sometimes used to mean the combination of both.

## Role Based Access Control

A secure, flexible, reliable, and standardized RBAC system that will conform to your application's custom Access Control Policy needs without the headache.

Role-based access control (RBAC) is an approach to restricting system access to authorized users. It is used by the majority of enterprises. RBAC is sometimes referred to as role-based security.

Role-Based-Access-Control (RBAC) is a policy neutral access control mechanism defined around roles and privileges. The components of RBAC such as role-abilities, user-role and user-abilities relationships make it simple to do user assignments. RBAC can be used to facilitate administration of security in large applications with hundreds of users and thousands of abilities. Although RBAC is different from MAC and DAC access control frameworks, it can enforce these policies without any complication. Its popularity is evident from the fact that many products and businesses are using it directly or indirectly.

**Rivnex Fort** implements NIST Level 1 standard RBAC, which separates the concepts of Users, Roles and Abilities. Roles are defined in a system, then abilities defined separately. Then the security administrator decides what role should be permitted to do what action, by assigning that role to the ability. Finally users are assigned to roles. While this is more than sufficient for most case scenarios, it's also possible for users to be assigned to abilities directly if the situation require that level of sophistication. The system does the rest.

**Rivnex Fort** then allows you to easily check if a User has the proper Access Rights that are needed to access a specific Resource (Does the User have Role_x or Ability_y assigned to them?).

When a User navigates to a restricted Resource your application will check if this User has the proper Access Rights to access this Resource:

- If the User has the proper Access Rights (Role/Ability) it will return 'true'.
- If the User does not have the proper Access Rights (Role/Ability) then it will return 'false'.

Because of the thought and care that went into designing our API, **Rivnex Fort** RBAC's simple and elegant API hides the power and complexity of it's core, allowing you to get your work done as fast and painless as possible.

## A Sense Of Security

While using **Rivnex Fort** RBAC's system you can feel safe and secure that you are using a powerful, professional tool developed by knowledgeable developers that are just as aware and concerned about application security as you are, and who work hard to release only the highest quality profession tools possible.

Even though we provide these tools for other developers to leverage, we use these tools in our own applications. Our goals towards quality and usefulness isn't just aimed at you. We want to make our lives easier too!

