# RevenueFlow – React frontend

A React + Vite frontend starter for the Subscription / Revenue Management microservices project.

## 1. Requirements
- Node.js 18 or newer
- Backend services running and registered with Eureka
- API Gateway running at `http://localhost:8080`

## 2. Run the frontend
```bash
npm install
npm run dev
```
Open `http://localhost:5173`.

The Vite development proxy forwards `/api/...` to `http://localhost:8080/...`, so the browser talks to the API Gateway rather than directly to individual services.

## 3. Expected gateway endpoints

The frontend currently uses these paths based on the project API structure:
- `POST /users/register`
- `POST /users/login`
- `GET /users/{id}` (profile)
- `GET /plans`
- `POST /plans` (create plan; admin UI)
- `POST /subscriptions/activate`
- `GET /subscriptions/{id}`
- `GET /subscriptions/user/{userId}/status`
- `PUT /subscriptions/{id}/cancel`
- `POST /subscriptions/{id}/renew`
- `GET /payments/{id}`

If your controller mappings differ, edit `src/config/endpoints.js` only.

## 4. Important: match your backend DTOs
The project backend request/response DTOs were not included with this frontend package. Therefore, request field names are centralized in `src/services/*` and the UI handles several common response shapes. Before final integration, compare these payloads with your Java controller DTOs:
- Login: `{ email, password }`
- Register: `{ name, email, password }`
- Activate: `{ userId, planId }`
- Create plan: `{ name, description, price, durationDays }`

For example, if your Java login DTO uses `username` instead of `email`, update `src/services/authService.js`. If activation expects `selectedPlanId`, update `src/services/subscriptionService.js`.

## 5. JWT behavior
After login, the frontend searches the response for a token in common fields (`token`, `accessToken`, `jwt`, including nested `data`). It stores it in localStorage and sends `Authorization: Bearer <token>` for subsequent requests.
If your backend uses a different token response property, update `extractToken()` in `src/services/authService.js`.

## 6. CORS / security
- Keep frontend API calls pointed at the Gateway (`/api`), not ports 8081/8082/8083.
- The Vite proxy helps during local development. For production, configure your deployment reverse proxy or set `VITE_API_BASE_URL` to your deployed Gateway URL.
- Do not disable JWT/security to make the UI work. Verify the login response, token format, and Gateway/service security configuration.

## 7. Suggested startup order
1. Eureka Server
2. User Service
3. Payment Service
4. Subscription Service
5. API Gateway
6. Frontend (`npm run dev`)

## 8. Troubleshooting
- `Network Error`: confirm Gateway is reachable at `http://localhost:8080` and services are UP in Eureka.
- `401 Unauthorized`: login first; check that the login endpoint is POST, the credentials match, the response contains a JWT, and the backend accepts the same bearer token.
- `404`: compare the controller `@RequestMapping` and `@GetMapping` paths with `src/config/endpoints.js`.
- `400`: compare request JSON property names/types with the Java request DTO.
- Gateway root `/` returning 404 is normal if no root route is configured.
