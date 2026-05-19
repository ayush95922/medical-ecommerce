# BUGS.md

## Known Limitations / Notes

### Razorpay (PaymentService.java)
- Uses raw REST calls instead of official Razorpay Java SDK (no SDK dependency needed)
- Works correctly for order creation and signature verification
- **To fix:** Add `com.razorpay:razorpay-java:1.4.5` to pom.xml for more robust SDK usage

### CORS
- Allowed origins hardcoded to `http://localhost:5173,http://localhost:3000`
- **For production:** Update `app.cors.allowed-origins` in application.properties

### Admin User Creation
- No admin registration endpoint exists (by design — security)
- **To create admin:** Manually set `role = 'ADMIN'` in MySQL after normal registration:
  ```sql
  UPDATE users SET role = 'ADMIN' WHERE email = 'admin@example.com';
  ```

## No Active Bugs
