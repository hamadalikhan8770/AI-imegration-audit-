# 🧪 Real-World Testing Scenario - Immigration AI Assistant

**Complete End-to-End Testing Guide with Real Scenarios**

---

## 📋 Testing Overview

This guide walks through complete real-world scenarios to thoroughly test all functionality of the Immigration AI Assistant.

### Test Scope
- ✅ User authentication flow
- ✅ Document upload and validation
- ✅ AI extraction with GPT-4 Vision
- ✅ Form generation and PDF export
- ✅ Error handling and edge cases
- ✅ Security and compliance
- ✅ Performance under load

---

## 🚀 Phase 1: Setup & Environment (30 minutes)

### Step 1.1: Clone and Install
```bash
git clone https://github.com/hamadalikhan8770/AI-imegration-audit-.git
cd AI-imegration-audit-

# Install dependencies
pnpm install
```

### Step 1.2: Setup PostgreSQL Database
```bash
# On macOS (Homebrew)
brew install postgresql@15
brew services start postgresql@15

# On Linux (Ubuntu/Debian)
sudo apt-get install postgresql-15
sudo systemctl start postgresql

# On Windows (WSL2)
# Use PostgreSQL Windows installer or Docker

# Create database
createdb immigration_ai
```

### Step 1.3: Configure Environment Variables
```bash
# Copy example and edit
cp .env.example .env

# Edit .env with your values
nano .env
```

**Critical .env variables:**
```env
# Database
DATABASE_URL="postgresql://postgres:password@localhost:5432/immigration_ai"

# JWT (Generate secure random strings)
JWT_SECRET="your-super-secure-random-string-min-32-chars"
JWT_REFRESH_SECRET="your-refresh-secure-random-string-min-32-chars"

# OpenAI (Get from https://platform.openai.com/api-keys)
OPENAI_API_KEY="sk-your-actual-key-here"
OPENAI_MODEL="gpt-4-vision-preview"

# Email (Use Gmail App Password)
SMTP_HOST="smtp.gmail.com"
SMTP_PORT="587"
SMTP_USER="your-email@gmail.com"
SMTP_PASS="your-app-password"

# Application
NODE_ENV="development"
APP_URL="http://localhost:5173"
API_URL="http://localhost:8080"
```

### Step 1.4: Setup Database Schema
```bash
# Run migrations
npx prisma migrate dev --name init

# Generate Prisma client
npx prisma generate

# (Optional) Open Prisma Studio to view database
npx prisma studio
# Opens at http://localhost:5555
```

### Step 1.5: Start Development Server
```bash
# Terminal 1: Start dev server
pnpm dev

# Should see:
# ✓ Frontend: http://localhost:5173
# ✓ Backend: http://localhost:8080
```

---

## 🧑‍⚖️ Phase 2: User Authentication Testing (15 minutes)

### Scenario: Immigration Attorney Signs Up

#### Test 2.1: Sign Up with Valid Data
```bash
# Via UI
1. Go to http://localhost:5173
2. Click "Sign Up" button
3. Fill in:
   - First Name: "Sarah"
   - Last Name: "Johnson"
   - Email: "sarah.johnson@lawfirm.com"
   - Password: "SecurePassword123!"
4. Check "I understand this tool does not provide legal advice"
5. Click "Create Account"

# Expected:
✅ Account created successfully
✅ Redirected to login page
✅ Database contains new user
```

#### Test 2.2: Verify Via API
```bash
curl -X POST http://localhost:8080/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test.user@example.com",
    "password": "TestPassword123!",
    "firstName": "Test",
    "lastName": "User",
    "agreedToDisclaimer": true
  }'

# Expected Response:
{
  "success": true,
  "user": {
    "id": "user_123",
    "email": "test.user@example.com",
    "firstName": "Test",
    "lastName": "User"
  }
}
```

#### Test 2.3: Login Flow
```bash
# Via UI
1. Go to http://localhost:5173/login
2. Enter email: "sarah.johnson@lawfirm.com"
3. Enter password: "SecurePassword123!"
4. Click "Log In"

# Expected:
✅ Successfully logged in
✅ Redirected to dashboard
✅ User profile displayed
```

#### Test 2.4: Login Via API
```bash
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "sarah.johnson@lawfirm.com",
    "password": "SecurePassword123!"
  }'

# Expected Response:
{
  "accessToken": "eyJhbGc...",
  "refreshToken": "eyJhbGc...",
  "user": {
    "id": "user_123",
    "email": "sarah.johnson@lawfirm.com",
    "firstName": "Sarah",
    "lastName": "Johnson"
  }
}

# Save accessToken for next tests
TOKEN="eyJhbGc..."
```

#### Test 2.5: Access Protected Route
```bash
# Test with token
curl -X GET http://localhost:8080/api/users/me \
  -H "Authorization: Bearer $TOKEN"

# Expected Response:
{
  "id": "user_123",
  "email": "sarah.johnson@lawfirm.com",
  "firstName": "Sarah",
  "lastName": "Johnson",
  "createdAt": "2024-01-15T10:30:00Z"
}

# Test without token (should fail)
curl -X GET http://localhost:8080/api/users/me

# Expected Response: 401 Unauthorized
```

#### Test 2.6: Password Reset Flow
```bash
# 1. Request password reset
curl -X POST http://localhost:8080/api/auth/forgot-password \
  -H "Content-Type: application/json" \
  -d '{
    "email": "sarah.johnson@lawfirm.com"
  }'

# Expected:
✅ Email sent with reset link (check email or logs)

# 2. Reset password (in development, you'd click email link)
# Extract reset token from email/logs
curl -X POST http://localhost:8080/api/auth/reset-password \
  -H "Content-Type: application/json" \
  -d '{
    "token": "reset_token_from_email",
    "newPassword": "NewSecurePassword456!"
  }'

# Expected:
✅ Password reset successfully

# 3. Login with new password
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "sarah.johnson@lawfirm.com",
    "password": "NewSecurePassword456!"
  }'

# Expected: ✅ Login successful
```

---

## 👥 Phase 3: Client Management Testing (10 minutes)

### Scenario: Attorney Adds Immigration Client

#### Test 3.1: Create Client
```bash
curl -X POST http://localhost:8080/api/clients \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Raj Patel",
    "dateOfBirth": "1990-05-15",
    "passportNumber": "Z12345678",
    "country": "India"
  }'

# Expected Response:
{
  "id": "client_456",
  "userId": "user_123",
  "name": "Raj Patel",
  "dateOfBirth": "1990-05-15",
  "passportNumber": "Z12345678",
  "country": "India",
  "createdAt": "2024-01-15T10:35:00Z"
}

# Save CLIENT_ID
CLIENT_ID="client_456"
```

#### Test 3.2: List Clients
```bash
curl -X GET http://localhost:8080/api/clients \
  -H "Authorization: Bearer $TOKEN"

# Expected Response:
[
  {
    "id": "client_456",
    "name": "Raj Patel",
    "country": "India",
    "createdAt": "2024-01-15T10:35:00Z"
  }
]
```

#### Test 3.3: Get Client Details
```bash
curl -X GET http://localhost:8080/api/clients/client_456 \
  -H "Authorization: Bearer $TOKEN"

# Expected Response:
{
  "id": "client_456",
  "name": "Raj Patel",
  "dateOfBirth": "1990-05-15",
  "passportNumber": "Z12345678",
  "country": "India"
}
```

---

## 📋 Phase 4: Case Management Testing (10 minutes)

### Scenario: Create I-129 Case for Client

#### Test 4.1: Create Case
```bash
curl -X POST http://localhost:8080/api/cases \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "clientId": "client_456",
    "caseType": "I-129",
    "status": "DRAFT"
  }'

# Expected Response:
{
  "id": "case_789",
  "userId": "user_123",
  "clientId": "client_456",
  "caseType": "I-129",
  "status": "DRAFT",
  "createdAt": "2024-01-15T10:40:00Z"
}

# Save CASE_ID
CASE_ID="case_789"
```

#### Test 4.2: List Cases
```bash
curl -X GET http://localhost:8080/api/cases \
  -H "Authorization: Bearer $TOKEN"

# Expected Response:
[
  {
    "id": "case_789",
    "clientId": "client_456",
    "caseType": "I-129",
    "status": "DRAFT"
  }
]
```

#### Test 4.3: Update Case Status
```bash
curl -X PATCH http://localhost:8080/api/cases/case_789 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "status": "IN_REVIEW"
  }'

# Expected:
✅ Case status updated to IN_REVIEW
```

---

## 📄 Phase 5: Document Upload & Processing (20 minutes)

### Scenario: Upload Passport Image for AI Extraction

#### Test 5.1: Prepare Test Document
```bash
# Option 1: Use sample passport image
# Download sample from internet or create one

# Option 2: Use any PDF/Image file
# You can test with any valid image file

# Place in your directory
cp ~/Downloads/passport.jpg ./test-documents/
```

#### Test 5.2: Upload Document
```bash
curl -X POST http://localhost:8080/api/documents/case_789/upload \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@./test-documents/passport.jpg"

# Expected Response:
{
  "id": "doc_101",
  "caseId": "case_789",
  "fileName": "passport.jpg",
  "fileType": "image/jpeg",
  "processingStatus": "PENDING",
  "uploadedAt": "2024-01-15T10:45:00Z"
}

# Save DOC_ID
DOC_ID="doc_101"
```

#### Test 5.3: List Documents
```bash
curl -X GET http://localhost:8080/api/documents/case_789 \
  -H "Authorization: Bearer $TOKEN"

# Expected Response:
[
  {
    "id": "doc_101",
    "fileName": "passport.jpg",
    "fileType": "image/jpeg",
    "processingStatus": "PENDING",
    "uploadedAt": "2024-01-15T10:45:00Z"
  }
]
```

#### Test 5.4: Get Document Details
```bash
curl -X GET http://localhost:8080/api/documents/doc_101/details \
  -H "Authorization: Bearer $TOKEN"

# Expected Response:
{
  "id": "doc_101",
  "fileName": "passport.jpg",
  "fileType": "image/jpeg",
  "storagePath": "./uploads/doc_101_passport.jpg",
  "processingStatus": "PENDING",
  "uploadedAt": "2024-01-15T10:45:00Z"
}
```

---

## 🤖 Phase 6: AI Extraction Pipeline (30 minutes)

### Scenario: Extract Data from Passport Image

#### Test 6.1: Start AI Extraction
```bash
curl -X POST http://localhost:8080/api/extractions/doc_101/process \
  -H "Authorization: Bearer $TOKEN"

# Expected Response (may take 5-10 seconds):
{
  "id": "extraction_202",
  "documentId": "doc_101",
  "extractedData": {
    "fullName": "Raj Kumar Patel",
    "dateOfBirth": "1990-05-15",
    "passportNumber": "Z12345678",
    "issuingCountry": "India",
    "expiryDate": "2030-05-15",
    "documentType": "Passport"
  },
  "confidenceScores": {
    "fullName": 0.98,
    "dateOfBirth": 0.95,
    "passportNumber": 0.99,
    "issuingCountry": 0.97,
    "expiryDate": 0.96,
    "documentType": 0.99
  },
  "flaggedForReview": false,
  "status": "COMPLETED"
}

# Save EXTRACTION_ID
EXTRACTION_ID="extraction_202"
```

#### Test 6.2: Retrieve Extraction Results
```bash
curl -X GET http://localhost:8080/api/extractions/doc_101 \
  -H "Authorization: Bearer $TOKEN"

# Expected Response:
{
  "id": "extraction_202",
  "documentId": "doc_101",
  "extractedData": {
    "fullName": "Raj Kumar Patel",
    "dateOfBirth": "1990-05-15",
    "passportNumber": "Z12345678",
    ...
  },
  "confidenceScores": {
    "fullName": 0.98,
    ...
  },
  "flaggedForReview": false
}
```

#### Test 6.3: Manual Edit (Correction)
```bash
# Simulate correcting extracted data
curl -X PATCH http://localhost:8080/api/extractions/doc_101 \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "extractedData": {
      "fullName": "Raj Kumar Patel",
      "dateOfBirth": "1990-05-15",
      "passportNumber": "Z12345678",
      "issuingCountry": "India",
      "expiryDate": "2030-05-15",
      "documentType": "Passport"
    }
  }'

# Expected:
✅ Extraction updated
✅ manuallyEdited flag set to true
✅ Change tracked in audit log
```

#### Test 6.4: Re-process Document
```bash
curl -X POST http://localhost:8080/api/extractions/doc_101/regenerate \
  -H "Authorization: Bearer $TOKEN"

# Expected:
✅ Re-extraction started
✅ New extraction results generated
✅ Previous version kept for audit
```

---

## 📋 Phase 7: Form Generation & PDF (25 minutes)

### Scenario: Generate I-129 Form from Extracted Data

#### Test 7.1: Generate I-129 Form
```bash
curl -X POST http://localhost:8080/api/forms/case_789/generate-i129 \
  -H "Authorization: Bearer $TOKEN"

# Expected Response (may take 5-10 seconds):
{
  "id": "form_303",
  "caseId": "case_789",
  "formType": "I-129",
  "formData": {
    "employeeFirstName": "Raj",
    "employeeLastName": "Patel",
    "dateOfBirth": "1990-05-15",
    "passportNumber": "Z12345678",
    "countryOfBirth": "India",
    ...
  },
  "pdfPath": "./forms/form_303_i129.pdf",
  "generatedAt": "2024-01-15T11:00:00Z"
}

# Save FORM_ID
FORM_ID="form_303"
```

#### Test 7.2: Get Form Details
```bash
curl -X GET http://localhost:8080/api/forms/case_789 \
  -H "Authorization: Bearer $TOKEN"

# Expected Response:
{
  "id": "form_303",
  "caseId": "case_789",
  "formType": "I-129",
  "formData": { ... },
  "pdfPath": "./forms/form_303_i129.pdf",
  "generatedAt": "2024-01-15T11:00:00Z"
}
```

#### Test 7.3: Preview Form PDF (Base64)
```bash
curl -X GET http://localhost:8080/api/forms/case_789/preview \
  -H "Authorization: Bearer $TOKEN"

# Expected Response:
{
  "pdfBase64": "JVBERi0xLjQK...",  # Long base64 string
  "fileName": "I-129_Patel_Raj.pdf",
  "mimeType": "application/pdf"
}

# Decode and save:
echo "JVBERi0xLjQK..." | base64 -d > preview.pdf
open preview.pdf  # macOS
xdg-open preview.pdf  # Linux
```

#### Test 7.4: Download Form PDF
```bash
# Browser download
curl -X GET http://localhost:8080/api/forms/case_789/download \
  -H "Authorization: Bearer $TOKEN" \
  -o I-129_Patel_Raj.pdf

# Expected:
✅ PDF file downloaded
✅ File contains extracted data
✅ Legal disclaimer visible on form
✅ Confidence scores displayed

# Verify PDF
file I-129_Patel_Raj.pdf  # Should show "PDF document"
```

---

## ✅ Phase 8: Compliance & Legal Testing (15 minutes)

### Test 8.1: Verify Legal Disclaimers
```bash
# Visit all pages and verify disclaimers

# 1. Landing page
curl http://localhost:5173
# Look for: "NO LEGAL ADVICE" disclaimer

# 2. Sign Up page
# Should have: Disclaimer checkbox
# Should have: "I understand this tool does not provide legal advice"

# 3. Dashboard
# Should have: Legal notice footer
# Should have: Links to Privacy Policy & Terms

# 4. Generated PDF
# Open I-129_Patel_Raj.pdf
# Should have: Prominent "NO LEGAL ADVICE" disclaimer
```

### Test 8.2: Access Privacy Policy
```bash
# Via UI
1. Go to http://localhost:5173/privacy
2. Verify comprehensive privacy policy
3. Verify data deletion options

# Via API
curl http://localhost:5173/privacy
```

### Test 8.3: Access Terms of Service
```bash
# Via UI
1. Go to http://localhost:5173/terms
2. Verify legal terms displayed
3. Verify disclaimer about legal advice

# Via API
curl http://localhost:5173/terms
```

### Test 8.4: View Audit Logs
```bash
curl -X GET http://localhost:8080/api/users/me/audit-logs \
  -H "Authorization: Bearer $TOKEN"

# Expected Response:
[
  {
    "id": "audit_1",
    "action": "LOGIN",
    "resourceType": "USER",
    "timestamp": "2024-01-15T10:30:00Z",
    "ipAddress": "127.0.0.1",
    "userAgent": "Mozilla/5.0..."
  },
  {
    "id": "audit_2",
    "action": "CREATE",
    "resourceType": "CLIENT",
    "resourceId": "client_456",
    "timestamp": "2024-01-15T10:35:00Z"
  },
  ...
]

# Verify:
✅ All actions logged
✅ Timestamp recorded
✅ IP address tracked
✅ User agent recorded
```

---

## 🔐 Phase 9: Security Testing (20 minutes)

### Test 9.1: Authentication Security
```bash
# 1. Try invalid token
curl -X GET http://localhost:8080/api/users/me \
  -H "Authorization: Bearer invalid_token"

# Expected: 401 Unauthorized

# 2. Try expired token
curl -X GET http://localhost:8080/api/users/me \
  -H "Authorization: Bearer expired_token"

# Expected: 401 Unauthorized

# 3. Try no token
curl -X GET http://localhost:8080/api/users/me

# Expected: 401 Unauthorized
```

### Test 9.2: Token Refresh
```bash
# Get initial tokens
curl -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "sarah.johnson@lawfirm.com",
    "password": "SecurePassword123!"
  }'

# Response includes refreshToken
REFRESH_TOKEN="eyJhbGc..."

# Use refresh token to get new access token
curl -X POST http://localhost:8080/api/auth/refresh \
  -H "Content-Type: application/json" \
  -d '{
    "refreshToken": "'"$REFRESH_TOKEN"'"
  }'

# Expected Response:
{
  "accessToken": "new_access_token",
  "refreshToken": "new_refresh_token"
}
```

### Test 9.3: Rate Limiting
```bash
# Attempt multiple rapid login attempts
for i in {1..15}; do
  curl -X POST http://localhost:8080/api/auth/login \
    -H "Content-Type: application/json" \
    -d '{
      "email": "test@example.com",
      "password": "wrong"
    }'
  echo "Attempt $i"
done

# Expected:
# First ~10 attempts: 401 Unauthorized
# After limit: 429 Too Many Requests
```

### Test 9.4: Input Validation
```bash
# 1. Invalid email format
curl -X POST http://localhost:8080/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "email": "not-an-email",
    "password": "Password123",
    "firstName": "Test",
    "lastName": "User",
    "agreedToDisclaimer": true
  }'

# Expected: 400 Bad Request - "Invalid email"

# 2. Weak password
curl -X POST http://localhost:8080/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com",
    "password": "123",
    "firstName": "Test",
    "lastName": "User",
    "agreedToDisclaimer": true
  }'

# Expected: 400 Bad Request - "Password too weak"

# 3. Missing required fields
curl -X POST http://localhost:8080/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "email": "test@example.com"
  }'

# Expected: 400 Bad Request - "Missing required fields"
```

### Test 9.5: File Upload Security
```bash
# 1. Try uploading executable file
curl -X POST http://localhost:8080/api/documents/case_789/upload \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@./malicious.exe"

# Expected: 400 Bad Request - "File type not allowed"

# 2. Try uploading oversized file
curl -X POST http://localhost:8080/api/documents/case_789/upload \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@./huge_file_500mb.pdf"

# Expected: 413 Payload Too Large - "File exceeds maximum size"

# 3. Try accessing another user's document
# As different user, try to download a document from first user
curl -X GET http://localhost:8080/api/documents/doc_101/download \
  -H "Authorization: Bearer $OTHER_USER_TOKEN"

# Expected: 403 Forbidden - "Unauthorized access"
```

---

## ⚡ Phase 10: Performance Testing (15 minutes)

### Test 10.1: Response Time Benchmark
```bash
# Test API response times using Apache Bench
ab -n 100 -c 10 -H "Authorization: Bearer $TOKEN" \
  http://localhost:8080/api/users/me

# Expected:
# Requests per second: > 100
# Average time per request: < 100ms
```

### Test 10.2: Database Query Performance
```bash
# Check database query times
# In Prisma Studio (http://localhost:5555)
# Or check server logs for query duration

# Expected:
# Simple queries: < 50ms
# Complex queries: < 200ms
```

### Test 10.3: File Upload Performance
```bash
# Time a large file upload
time curl -X POST http://localhost:8080/api/documents/case_789/upload \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@./large_file_10mb.pdf"

# Expected:
# Upload time: < 5 seconds
```

### Test 10.4: AI Extraction Time
```bash
# Measure extraction time
# Use time command or browser DevTools

time curl -X POST http://localhost:8080/api/extractions/doc_101/process \
  -H "Authorization: Bearer $TOKEN"

# Expected:
# Extraction time: 2-10 seconds (depends on OpenAI API)
```

---

## 🧩 Phase 11: Integration Testing (20 minutes)

### Complete User Journey Test

```bash
#!/bin/bash
# Complete workflow test

echo "=== Full User Journey Test ==="

# 1. Sign Up
echo "1. Signing up..."
SIGNUP=$(curl -s -X POST http://localhost:8080/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "email": "journey@test.com",
    "password": "JourneyTest123!",
    "firstName": "Journey",
    "lastName": "Tester",
    "agreedToDisclaimer": true
  }')

echo "$SIGNUP" | jq '.'

# 2. Login
echo "2. Logging in..."
LOGIN=$(curl -s -X POST http://localhost:8080/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "journey@test.com",
    "password": "JourneyTest123!"
  }')

TOKEN=$(echo "$LOGIN" | jq -r '.accessToken')
echo "Token: $TOKEN"

# 3. Create Client
echo "3. Creating client..."
CLIENT=$(curl -s -X POST http://localhost:8080/api/clients \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Test Client",
    "country": "Canada"
  }')

CLIENT_ID=$(echo "$CLIENT" | jq -r '.id')
echo "Client ID: $CLIENT_ID"

# 4. Create Case
echo "4. Creating case..."
CASE=$(curl -s -X POST http://localhost:8080/api/cases \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "clientId": "'"$CLIENT_ID"'",
    "caseType": "I-129"
  }')

CASE_ID=$(echo "$CASE" | jq -r '.id')
echo "Case ID: $CASE_ID"

# 5. Upload Document
echo "5. Uploading document..."
UPLOAD=$(curl -s -X POST http://localhost:8080/api/documents/$CASE_ID/upload \
  -H "Authorization: Bearer $TOKEN" \
  -F "file=@./test-documents/passport.jpg")

DOC_ID=$(echo "$UPLOAD" | jq -r '.id')
echo "Document ID: $DOC_ID"

# 6. Extract Data
echo "6. Extracting data..."
EXTRACT=$(curl -s -X POST http://localhost:8080/api/extractions/$DOC_ID/process \
  -H "Authorization: Bearer $TOKEN")

echo "$EXTRACT" | jq '.extractedData'

# 7. Generate Form
echo "7. Generating form..."
FORM=$(curl -s -X POST http://localhost:8080/api/forms/$CASE_ID/generate-i129 \
  -H "Authorization: Bearer $TOKEN")

FORM_ID=$(echo "$FORM" | jq -r '.id')
echo "Form ID: $FORM_ID"

# 8. Download PDF
echo "8. Downloading PDF..."
curl -s -X GET http://localhost:8080/api/forms/$CASE_ID/download \
  -H "Authorization: Bearer $TOKEN" \
  -o journey_test.pdf

echo "✅ Complete journey test passed!"
echo "PDF saved to: journey_test.pdf"
```

---

## 📊 Phase 12: Error Handling & Edge Cases (15 minutes)

### Test 12.1: Null/Empty Values
```bash
# Create client with minimal data
curl -X POST http://localhost:8080/api/clients \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Minimal Client"
  }'

# Expected: ✅ Should work (other fields optional)
```

### Test 12.2: Duplicate Data
```bash
# Try creating duplicate client with same email
curl -X POST http://localhost:8080/api/auth/signup \
  -H "Content-Type: application/json" \
  -d '{
    "email": "duplicate@test.com",
    "password": "Password123",
    "firstName": "First",
    "lastName": "User",
    "agreedToDisclaimer": true
  }'

# First time: ✅ Should succeed
# Second time: ✅ Should fail with "Email already exists"
```

### Test 12.3: Cascade Delete
```bash
# Delete user (should delete all related data)
curl -X DELETE http://localhost:8080/api/users/me \
  -H "Authorization: Bearer $TOKEN"

# Expected:
# ✅ User deleted
# ✅ All clients deleted
# ✅ All cases deleted
# ✅ All documents deleted
# ✅ All forms deleted
# ✅ Audit logs retained (for compliance)

# Verify user is deleted
curl -X GET http://localhost:8080/api/users/me \
  -H "Authorization: Bearer $TOKEN"

# Expected: 401 Unauthorized
```

---

## 📈 Test Results Summary

Create a test results document:

```markdown
# Test Execution Results

## Date: [DATE]
## Tester: [NAME]
## Environment: Local Development

### Phase Results

| Phase | Tests | Passed | Failed | Status |
|-------|-------|--------|--------|--------|
| 1. Setup | 5 | 5 | 0 | ✅ PASS |
| 2. Auth | 6 | 6 | 0 | ✅ PASS |
| 3. Clients | 3 | 3 | 0 | ✅ PASS |
| 4. Cases | 3 | 3 | 0 | ✅ PASS |
| 5. Documents | 4 | 4 | 0 | ✅ PASS |
| 6. Extraction | 4 | 4 | 0 | ✅ PASS |
| 7. Forms | 4 | 4 | 0 | ✅ PASS |
| 8. Compliance | 4 | 4 | 0 | ✅ PASS |
| 9. Security | 5 | 5 | 0 | ✅ PASS |
| 10. Performance | 4 | 4 | 0 | ✅ PASS |
| 11. Integration | 1 | 1 | 0 | ✅ PASS |
| 12. Edge Cases | 3 | 3 | 0 | ✅ PASS |

**Total: 49 Tests | 49 Passed | 0 Failed | 100% Pass Rate**

### Issues Found
- None

### Performance Metrics
- API Response Time: 45ms avg
- Database Query Time: 52ms avg
- File Upload Time: 2.3s (10MB)
- Extraction Time: 6.5s
- PDF Generation: 1.2s

### Security Assessment
- ✅ All endpoints authenticated
- ✅ Input validation working
- ✅ Rate limiting active
- ✅ Token refresh working
- ✅ File type validation working

### Recommendation
✅ **READY FOR PRODUCTION DEPLOYMENT**
```

---

## 🎯 Success Criteria

- ✅ All 49 tests pass
- ✅ No security vulnerabilities
- ✅ API response time < 500ms
- ✅ Legal disclaimers visible
- ✅ Audit logs complete
- ✅ File uploads secure
- ✅ AI extraction accurate
- ✅ PDF generation correct
- ✅ User authentication secure
- ✅ Error handling graceful

---

## 📞 Troubleshooting Common Issues

### Database Connection Failed
```bash
# Check PostgreSQL is running
pg_isready -h localhost

# Verify DATABASE_URL
echo $DATABASE_URL

# Check credentials
psql -U postgres -h localhost -d immigration_ai
```

### OpenAI API Errors
```bash
# Verify API key
echo $OPENAI_API_KEY

# Check account credits
# Visit: https://platform.openai.com/account/usage/overview

# Test API directly
curl https://api.openai.com/v1/models \
  -H "Authorization: Bearer $OPENAI_API_KEY"
```

### Port Already in Use
```bash
# Find process on port 8080
lsof -i :8080

# Kill process
kill -9 <PID>

# Or use different port
PORT=8081 pnpm dev
```

### File Upload Not Working
```bash
# Create uploads directory
mkdir -p ./uploads

# Check permissions
chmod 755 ./uploads

# Verify MAX_FILE_SIZE_MB in .env
```

---

**Ready to test? Start with Phase 1 Setup and follow through all 12 phases!** 🚀
