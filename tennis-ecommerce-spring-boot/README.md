# Tennis & 3/4 — E-commerce Platform

Academic project (JEE, 2025–2026): an online store for tennis equipment with a customer storefront and a separate admin dashboard.

**Stack:** Spring Boot (MVC, Data JPA, Security) · JSP + JSTL · Bootstrap 5 · MySQL · Maven · Postman

![Catalog](screenshots/11-catalog.png)

## Features

- **Customers:** register, log in, browse and search the catalog, manage a cart, place orders, see order history and status.
- **Admins:** dashboard with statistics, product CRUD, accept or refuse orders, manage users.

## Security

- Passwords hashed with BCrypt (10 rounds).
- Role-based access control (`ROLE_USER` / `ROLE_ADMIN`): users cannot reach admin endpoints.
- Spring Security session management with expiry.
- SQL injection prevented with JPA parameterized queries.

## Testing

22 functional tests passed (registration, login, cart, orders, admin actions). Measured response times: catalog page 1.2 s, login 180 ms, search 95 ms.

| Admin dashboard | Class diagram |
|---|---|
| ![](screenshots/17-admin-dashboard.png) | ![](screenshots/05-class-diagram.png) |
