# Technical Challenge: Ethio-Delivery Driver Portal

## 1. The Mission
You have **60 minutes** to build and secure a responsive driver dispatch portal for a logistics and delivery company operating across Ethiopian trade corridors. You are expected to deliver a **Mobile-First** web app that handles driver authentication, order browsing, and role-based access control.

### How the User Interacts with the App:
1. **Public Browsing:** Any driver can visit the home page to view available **Delivery Requests** across key trade routes.
2. **Authentication:** A driver logs in with their credentials to establish a session.
3. **Role Restrictions:** High-value/restricted orders require special clearance (`hazmat_certified`). Uncertified drivers (`standard_driver`) should see these orders visually flagged as locked or restricted.
4. **My Assigned Orders:** Once logged in, a driver can navigate to their private **"My Orders"** page to view the specific delivery jobs currently assigned to them. Unauthenticated visitors trying to access this page must be redirected to the Login page.

---

## 2. Technical Constraints
* **Frontend:** React (Vite skeleton).
* **Backend:** Node.js / Express.
* **Design:** **Mobile-First is mandatory.** Design for small screens (375px+) first, then scale up for desktop.
* **Resources:** AI tools, search engines, and documentation are all permitted.

---

## 3. Data & API Requirements

### Mock Order Data (To be returned by `GET /api/orders`)
| ID | Route (Origin $\rightarrow$ Destination) | Payout | Required Clearance |
| :--- | :--- | :--- | :--- |
| 1 | Modjo Dry Port $\rightarrow$ Addis Ababa (Kality) | 25,000 ETB | `standard_driver` |
| 2 | Addis Ababa $\rightarrow$ Hawassa Industrial Park | 40,000 ETB | `standard_driver` |
| 3 | Dire Dawa Dry Port $\rightarrow$ Moyale Border | 120,000 ETB | `hazmat_certified` |

### Required Endpoints
* `POST /api/login`: Returns a mock JWT and user object: `{ "token": "...", "user": { "name": "...", "role": "..." } }`.
* `GET /api/orders`: Public endpoint returning the list of available delivery orders.
* `GET /api/my-orders`: **Protected** endpoint. Returns active delivery orders assigned to the logged-in user.

---

## 4. Specific Tasks

### Part 1: Backend Security
Fill in the placeholders in `middleware.js`:
* **`authenticateUser`**: Validate the `Authorization: Bearer <token>` header.
* **`authorizeClearance`**: Create a higher-order middleware restricting route access based on driver clearance (`standard_driver` vs. `hazmat_certified`).

### Part 2: Frontend Integration
* **Login Page:** Authenticate users and store session state globally.
* **Available Orders Page (`/`):** Display orders in a mobile-optimized card layout. **UX Challenge:** Visually flag restricted/hazardous orders (e.g., warning badges, locked claim buttons for standard drivers).
* **My Orders Page:** Display assigned delivery jobs. Ensure unauthenticated visitors are redirected to the Login view.

---

## 5. Evaluation Criteria
* **Architectural Integrity:** Does the Auth/Authz logic prevent standard drivers from accessing restricted endpoints?
* **Mobile-First Design:** Is the layout readable and actionable on mobile viewports?
* **Error Handling:** Does the UI handle `401 Unauthorized` and `403 Forbidden` responses cleanly?
* **Code Clarity:** Is the code clean, organized, and modular?
