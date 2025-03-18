# Git Related

https://youtu.be/S7XpTAnSDL4?si=97yMlUm5z0uYpuBT

# Frontend Related
- Tailwind CSS tutorial
    - https://youtu.be/tS7upsfuxmo?si=35n7avTBlNgTyV5B
- Next.js tutorial (assuming you know HTML, CSS, JS)
    - https://youtu.be/ZVnjOPwW4ZA?si=-V_loT7x9usFlnuj

# Backend Related
- Authentication tutorial
    - https://youtu.be/kM1fPt1BcLc?si=B19EQE56SrsdBAiH
    - https://learn.microsoft.com/en-us/aspnet/core/security/authentication/identity?view=aspnetcore-9.0&tabs=visual-studio (Really good docs)
    - https://stackoverflow.com/questions/67310543/how-use-a-jwt-token-to-retrieve-current-user-data-in-net-core-api (EXCELLENT tool on explaining JWT authentication and how to access it within a controller)
- Dotnet Documentation
    - https://learn.microsoft.com/en-us/aspnet/core/web-api/?view=aspnetcore-9.0
- How to use dotnet:
    - https://youtu.be/6YIRKBsRWVI?si=d0qwZ3ZGYOPcDBkL
- Tutorial on making a database entity
    - https://learn.microsoft.com/en-us/training/modules/persist-data-ef-core/3-migrations

# Making actual API controller (helps with this March 17th week tasks)

To do work in the backend, it would be nice to know a lot about what HTTP is, helps a lot understanding the core parts of a website:
https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Overview

- After learning about HTTP learning about the JWT token will HELP A LOT, provides insight to a later feature of the application where we can use a users token to create tasks only specific to them and security reasons aswell. So basically a user cant make a task or whatever for another user. 
    - https://jwt.io/introduction

API documenation (basics of apis): https://developer.mozilla.org/en-US/docs/Learn_web_development/Extensions/Client-side_APIs/Introduction

Relating on how to make a basic CRUD API controller:
https://www.freecodecamp.org/news/build-crud-operations-with-dotnet-core-handbook/#heading-step-11-create-the-todocontroller-class

Particulary with the link above the useful steps but will have to modified to be catered towards the project will be:
* Step 5
* Step 8
* Step 9
* Step 10 (maybe)
* Step 11
* Step 14 - 19

Working example of a dotnet api from the microsoft tutorial: https://learn.microsoft.com/en-us/aspnet/core/tutorials/first-web-api?view=aspnetcore-9.0&tabs=visual-studio