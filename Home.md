### Authentication & Authorization

The process of authorization is distinct from that of authentication. Whereas authentication is the process of verifying that "you are who you say you are", authorization is the process of verifying that "you are permitted to do what you are trying to do". Authorization thus presupposes authentication.

For example when someone tries to log on a system, they are usually first requested to identify themselves with a login name and support that with a password. Afterwards, this combination is checked against an existing login-password validity record to check if the combination is authentic. If so, the user becomes authenticated (i.e. the identification he supplied in step 1 is valid, or authentic). Finally, a set of pre-defined abilities and restrictions for that particular login name is assigned to this user, which completes the final step, authorization. Even though authorization cannot occur without authentication, the former term is sometimes used to mean the combination of both.

### Role Based Access Control

A secure, flexible, reliable, and standardized RBAC system that will conform to your application's custom Access Control Policy needs without the headache.

Role-based access control (RBAC) is an approach to restricting system access to authorized users. It is used by the majority of enterprises. RBAC is sometimes referred to as role-based security.

Role-Based-Access-Control (RBAC) is a policy neutral access control mechanism defined around roles and privileges. The components of RBAC such as role-abilities, user-role and user-abilities relationships make it simple to do user assignments. RBAC can be used to facilitate administration of security in large applications with hundreds of users and thousands of abilities. Although RBAC is different from MAC and DAC access control frameworks, it can enforce these policies without any complication. Its popularity is evident from the fact that many products and businesses are using it directly or indirectly.

**Rivnex Fort** implements NIST Level 1 standard RBAC, which separates the concepts of Users, Roles and Abilities. Roles are defined in a system, then abilities defined separately. Then the security administrator decides what role should be permitted to do what action, by assigning that role to the ability. Finally users are assigned to roles. While this is more than sufficient for most case scenarios, it's also possible for users to be assigned to abilities directly if the situation require that level of sophistication. The system does the rest.

**Rivnex Fort** then allows you to easily check if a User has the proper Access Rights that are needed to access a specific Resource (Does the User have Role_x or Ability_y assigned to them?).

When a User navigates to a restricted Resource your application will check if this User has the proper Access Rights to access this Resource:

- If the User has the proper Access Rights (Role/Ability) it will return 'true'.
- If the User does not have the proper Access Rights (Role/Ability) then it will return 'false'.

Because of the thought and care that went into designing our API, **Rivnex Fort** RBAC's simple and elegant API hides the power and complexity of it's core, allowing you to get your work done as fast and painless as possible.

### A Sense Of Security

While using **Rivnex Fort** RBAC's system you can feel safe and secure that you are using a powerful, professional tool developed by knowledgeable developers that are just as aware and concerned about application security as you are, and who work hard to release only the highest quality profession tools possible.

Even though we provide these tools for other developers to leverage, we use these tools in our own applications. Our goals towards quality and usefulness isn't just aimed at you. We want to make our lives easier too!

