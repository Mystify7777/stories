# Chapter 3: Roles and Permissions

The README lists role-based access control as a security feature. The code has roles. What it does not have is any decision that depends on one. This chapter separates the two, because the difference matters the moment a second kind of user is added.

## What exists

`Role` is an enum with four values: `ROLE_OWNER`, `ROLE_STAFF`, `ROLE_ADMIN`, and `ROLE_BUYER`. A `User` stores one. When a token is issued, the role goes into the token as a claim named `role`, and `UserPrincipal` exposes it as the user's single granted authority. The security configuration turns on method-level security. The context document describes staff members with "restricted permissions" and buyers who browse and send inquiries.

## What does not

No controller or service in the reviewed source calls `hasRole`, `hasAuthority`, or `@PreAuthorize`, and the security filter chain makes no role-based decisions: every non-public route needs authentication and nothing more. Method security is enabled and unused.

Authorization is entirely ownership (Chapter 2). A registered buyer who creates a shop and adds products is not stopped by anything, because the only question the system asks is "does this shop belong to the caller?"

## The role is chosen by the client

Registration accepts a `role` field in the request body. If it is absent the account becomes an owner; otherwise the server stores whatever value arrived, including `ROLE_ADMIN`. The web client offers only Owner and Buyer, maps the choice to the enum, and falls back to Staff for an unrecognized value. That fallback and the server's default of Owner disagree, though neither is reachable from the interface as written.

Any future role-based policy should review existing assignments before granting privileges and limit who can assign those roles. Registration data alone cannot establish a user's authority.

## The author's own backlog agrees

The project's full-scan audit lists "role-based capability refinement (OWNER/STAFF/BUYER)" in its fourth phase, after reliability, tests, and observability. The audit does not claim roles are enforced. The README's wording is where the gap opens: it lists role-based access control under "Security" as if it were a present capability.

## What a real boundary would need

A defensible version needs three decisions that the code has not yet made: which roles can be self-assigned at registration (probably none beyond a default), which operations each role may perform, and how staff relate to an owner's shops. The last is the substantial one. Staff would need to act on shops they do not own, which breaks the ownership-only model Chapter 2 describes and would require a membership relationship that no entity currently represents.

## Evidence trail

- [Role enum](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/user/entity/Role.java)
- [AuthService.register: role taken from the request](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/auth/service/AuthService.java)
- [RegisterRequest](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/auth/dto/RegisterRequest.java) and [UserPrincipal](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/config/security/UserPrincipal.java)
- [SecurityConfig](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/backend/src/main/java/com/stocksphere/config/security/SecurityConfig.java)
- [Frontend role mapping in App.jsx](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/frontend/src/App.jsx)
- [Full-scan audit, phase 4](https://github.com/Mystify7777/StockSphere/blob/12a9d850567648a65895bac250ed6d7bb96973c2/docs/fullscan.md)

## What was not done in this review

The code reads the role for display and authentication. This review found no role-based permission checks in the application and did not exercise the API using different accounts.
