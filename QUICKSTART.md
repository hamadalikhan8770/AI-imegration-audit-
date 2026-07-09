# Immigration AI Assistant - Quick Start Guide

## Prerequisites

1. Node.js 18+ and pnpm
2. PostgreSQL database
3. OpenAI API key (GPT-4 Vision)
4. SMTP credentials for email (optional for development)

## Setup Instructions

### 1. Install Dependencies

```bash
pnpm install
```

### 2. Configure Environment Variables

Copy `.env.example` to `.env` and fill in your values:

```bash
cp .env.example .env
```

**Critical variables to set:**
```
DATABASE_URL=postgresql://user:password@localhost:5432/immigration_ai
JWT_SECRET=your-random-secret-key-min-32-chars
OPENAI_API_KEY=sk-your-actual-key
SMTP_USER=your-email@gmail.com
SMTP_PASS=your-app-password
```

### 3. Setup Database

Create PostgreSQL database and run Prisma migrations:

```bash
npx prisma migrate dev --name init
```

This will:
- Create all tables
- Set up relationships
- Create indexes

### 4. Start Development Server

```bash
pnpm dev
```

The app will be available at:
- **Frontend**: http://localhost:5173
- **Backend API**: http://localhost:8080

### 5. Test the Application

1. **Open Landing Page**
   - Go to http://localhost:5173
   - Review features and legal disclaimers

2. **Create Account**
   - Click "Get Started" or "Sign Up"
   - Fill in name, email, password
   - **IMPORTANT**: Check "I understand this tool does not provide legal advice"
   - Submit (email verification skipped in dev)

3. **Login**
   - Use your email and password
   - You should see the Dashboard

4. **Create a Client**
   - Dashboard will guide you through next steps
   - API: POST /api/clients with client data

5. **Test API**
   - Use tools like Postman or curl
   - All protected endpoints need Bearer token in Authorization header
   - Example: `Authorization: Bearer <your_access_token>`

---

## API Authentication

All protected endpoints require:

```
Authorization: Bearer <accessToken>
Content-Type: application/json
```

### Getting a Token

1. **Sign Up**
   ```bash
   curl -X POST http://localhost:8080/api/auth/signup \
     -H "Content-Type: application/json" \
     -d '{
       "email": "user@example.com",
       "password": "Password123",
       "firstName": "John",
       "lastName": "Doe",
       "agreedToDisclaimer": true
     }'
   ```

2. **Login**
   ```bash
   curl -X POST http://localhost:8080/api/auth/login \
     -H "Content-Type: application/json" \
     -d '{
       "email": "user@example.com",
       "password": "Password123"
     }'
   ```
   Response includes `accessToken` and `refreshToken`

3. **Use Token**
   ```bash
   curl -X GET http://localhost:8080/api/users/me \
     -H "Authorization: Bearer <accessToken>"
   ```

---

## File Upload Testing

### 1. Create a Client
```bash
curl -X POST http://localhost:8080/api/clients \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "John Doe",
    "country": "India"
  }'
```

### 2. Create a Case
```bash
curl -X POST http://localhost:8080/api/cases \
  -H "Authorization: Bearer <token>" \
  -H "Content-Type: application/json" \
  -d '{
    "clientId": "<client_id>",
    "caseType": "I-129"
  }'
```

### 3. Upload Document
```bash
curl -X POST http://localhost:8080/api/documents/<case_id>/upload \
  -H "Authorization: Bearer <token>" \
  -F "file=@/path/to/passport.pdf"
```

### 4. Extract Data
```bash
curl -X POST http://localhost:8080/api/extractions/<document_id>/process \
  -H "Authorization: Bearer <token>"
```

### 5. Generate Form
```bash
curl -X POST http://localhost:8080/api/forms/<case_id>/generate-i129 \
  -H "Authorization: Bearer <token>"
```

---

## Development Features

### TypeScript Checking
```bash
pnpm typecheck
```

### Run Tests
```bash
pnpm test
```

### Database Studio (Prisma)
```bash
npx prisma studio
```

Opens visual database explorer at http://localhost:5555

### View Logs

**Prisma Migration Logs**
```bash
ls prisma/migrations/
```

**Application Logs**
Check terminal output where `pnpm dev` is running

---

## Troubleshooting

### "Database connection failed"
- Ensure PostgreSQL is running
- Check DATABASE_URL in .env
- Verify database exists

### "OpenAI API error"
- Verify OPENAI_API_KEY is correct
- Check API key has GPT-4 Vision access
- Ensure account has sufficient credits

### "Port 8080 already in use"
```bash
# Kill process on port 8080
lsof -i :8080
kill -9 <PID>
```

### "Email not sending"
- This is normal in development
- Verify SMTP settings in .env
- Check spam folder
- Consider using Mailtrap for testing

### "File upload fails"
- Check MAX_FILE_SIZE_MB in .env
- Verify file type is supported (PDF, images, Word, text)
- Ensure uploads/ directory exists and is writable

---

## Production Deployment

### Build for Production

```bash
pnpm build
```

This creates:
- `dist/spa/` - Frontend bundle
- `dist/server/` - Backend bundle

### Environment Variables for Production

Update `.env` with production values:
- Use strong JWT_SECRET
- Real database URL
- Production OpenAI API key
- Real SMTP credentials
- APP_URL pointing to production domain
- ALLOW_CORS_ORIGIN pointing to frontend domain

### Deploy Options

1. **Netlify**
   - Frontend on Netlify
   - Backend as serverless functions

2. **Vercel**
   - Both frontend and backend on Vercel

3. **Self-hosted**
   - Run `pnpm start`
   - Use reverse proxy (nginx/Apache)
   - Enable HTTPS with Let's Encrypt

---

## Legal Compliance Checklist

Before deploying:

- ✅ "NO LEGAL ADVICE" disclaimer on every page
- ✅ Privacy Policy page accessible
- ✅ Terms of Service page accessible
- ✅ Signup has legal disclaimer checkbox
- ✅ Disclaimer visible in PDF forms
- ✅ Account deletion removes all data
- ✅ Audit logs track all user actions

---

## Monitoring & Maintenance

### Check Application Health
```bash
curl http://localhost:8080/api/ping
```

### View Audit Logs
```bash
curl -X GET http://localhost:8080/api/users/me/audit-logs \
  -H "Authorization: Bearer <token>"
```

### Database Backups
```bash
# Backup PostgreSQL
pg_dump immigration_ai > backup.sql

# Restore
psql immigration_ai < backup.sql
```

---

## Support & Documentation

- **Prisma Docs**: https://www.prisma.io/docs/
- **Express Docs**: https://expressjs.com/
- **OpenAI API**: https://platform.openai.com/docs/
- **React Router**: https://reactrouter.com/
- **Tailwind CSS**: https://tailwindcss.com/

---

## Next Steps

1. ✅ Complete all 6 testing phases (see TESTING.md)
2. ✅ Deploy to production
3. ✅ Monitor performance and errors
4. ✅ Gather user feedback
5. ✅ Iterate on features

---

**Ready to test? Start with** `pnpm dev` **and open http://localhost:5173**
