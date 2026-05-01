Developed a RESTful online banking backend application using Spring Tool Suite (STS) with a layered architecture
(Controller → Service → DAO → Repository) featuring three core modules:
• Authentication & User Management — Registration with validation (email, password strength, role), account
auto-generation via utility class, and credential verification with custom exception handling.
• Transaction Processing — Fund transfers between accounts with source/destination account resolution, balance
tracking, and transaction history with date logging.
• Admin Dashboard APIs — Endpoints to fetch all users, accounts, and transactions with proper HTTP status codes
and standardized ApiResponse<T> wrappers
