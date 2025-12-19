# AI Mortgage Advisor - UAE

A production-grade conversational AI agent that helps users decide whether to buy or rent a property in the UAE, or whether to refinance their mortgage.

## 🎥 Loom Walkthrough Video

[Click here to watch the Loom video](https://drive.google.com/file/d/1d8zoLCHfUzk2BBVh2uhfHtSF9V4-h-ML/view?usp=drive_link)



## 🎯 Features

- **User Authentication**: Secure Login and Signup for personalized experience
- **User Profile Management**: Dedicated page to manage user details and documents
- **Vision Integration**: Upload salary slips (images/PDFs) for automatic financial data extraction
- **Local OCR & PII Handling**: Securely extract text and redact sensitive PII (IBAN, Name, Bank Account) locally, ensuring no raw data is sent to the LLM.
- **Document Management**: View a list of all uploaded documents and their extracted salary data on the profile page.
- **Conversational AI Interface**: ChatGPT-like UI with streaming responses
- **Deterministic Calculations**: All math is performed by backend functions (LLM never does math)
- **Function Calling**: Gemini LLM uses function calling to invoke backend calculations
- **Deterministic Follow-up Logic**: Backend proactively triggers tool calls or provides estimates for follow-up questions (e.g., "affordable property price," "EMI").
- **Buy vs Rent Analysis**: Compare monthly costs and get recommendations
- **Mortgage Calculations**: EMI, LTV, and upfront costs calculations
- **Lead Capture**: Collect user information for follow-up assistance
- **Mobile Responsive**: Works seamlessly on desktop and mobile devices

## 📋 Domain Constants (UAE Mortgage Rules)

- **Maximum LTV**: 80%
- **Required Down Payment**: 20%
- **Upfront Costs**: 7% of property price (4% transfer + 2% agency + 1% misc)
- **Interest Rate**: 4.5% per year
- **Maximum Tenure**: 25 years

## 🏗️ Project Structure

```
.
├── backend/
│   ├── __init__.py
│   ├── main.py                 # FastAPI application and core chat orchestration
│   ├── auth.py                 # Authentication routes (login, signup, token)
│   ├── models.py               # Database models (User, UserDocument)
│   ├── crud.py                 # CRUD operations for database
│   ├── schemas.py              # Pydantic schemas for data validation
│   ├── database.py             # SQLAlchemy engine and session configuration
│   ├── llm/
│   │   ├── __init__.py
│   │   └── gemini_client.py   # Gemini LLM client with function calling and message formatting
│   └── services/
│       ├── __init__.py
│       ├── mortgage_service.py # Business logic layer for mortgage calculations
│       └── vision_service.py   # Local OCR, PII redaction, and financial data extraction
├── frontend/
│   ├── src/
│   │   ├── assets/              # Static assets
│   │   ├── components/        # Reusable React components (e.g., SalarySummaryCard, ChatMessage)
│   │   ├── pages/               # Login, Signup, Profile, Chat, Upload Salary Slip pages
│   │   ├── services/          # API service layer
│   │   ├── types/             # TypeScript interfaces for data structures
│   │   ├── App.tsx            # Main app component with routing
│   │   └── main.tsx           # Entry point
│   ├── package.json
│   └── vite.config.ts
├── requirements.txt           # Python dependencies
└── README.md

```

## 🚀 Setup Instructions

### Prerequisites

- Python 3.9+
- Node.js 18+
- Gemini API Key ([Get one here](https://makersuite.google.com/app/apikey))
- Docker (recommended for database setup)

### Backend Setup

1. **Navigate to the project root**:
   ```bash
   cd challenge
   ```

2. **Create a virtual environment** (recommended):
   ```bash
   python -m venv venv
   ```

3. **Activate virtual environment**:
   - Windows:
     ```bash
     venv\Scripts\activate
     ```
   - macOS/Linux:
     ```bash
     source venv/bin/activate
     ```

4. **Install Python dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

5. **Set up environment variables**:
   Create a `.env` file in the project root:
   ```env
   GEMINI_API_KEY=your_gemini_api_key_here
   PORT=8000
   HOST=0.0.0.0
   ```

7. **Database Setup**:
   For local development, we'll use SQLite. No separate setup is required initially, but the database file will be created when you run the FastAPI application.

8. **Run the backend server**:
   ```bash
   python -m uvicorn backend.main:app --reload --host 0.0.0.0 --port 8000
   ```

   The API will be available at `http://localhost:8000`

### Frontend Setup

1. **Navigate to frontend directory**:
   ```bash
   cd frontend
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Create `.env` file** (optional, defaults to localhost:8000):
   ```env
   VITE_API_URL=http://localhost:8000
   ```

4. **Start the development server**:
   ```bash
   npm run dev
   ```

   The frontend will be available at `http://localhost:3000`

## 📡 API Endpoints

### Authentication & User Management
- **POST `/api/signup`**: Register a new user.
- **POST `/api/login`**: Authenticate user and get JWT token.
- **GET `/api/profile`**: Get current user profile (requires authentication).
- **PUT `/api/profile`**: Update current user profile (requires authentication).
- **POST `/api/upload-salary-slip`**: Upload a salary slip for financial data extraction (requires authentication).
  - **Request**: `multipart/form-data` with `file`.
  - **Response**: `Document` object with `extracted_salary_data`.
- **GET `/api/profile/documents`**: Get list of user's uploaded documents (requires authentication).

### Chat
- **POST `/api/chat`**: Send a chat message and receive a streaming response.

**Request Body**:
```json
{
  "message": "I want to buy a 2M AED apartment",
  "conversation_id": "optional-conversation-id"
}
```

**Response**: Streaming text response with conversation ID in headers.

### POST `/api/lead-capture`
Capture lead information after conversation.

**Request Body**:
```json
{
  "conversation_id": "conversation-id",
  "name": "John Doe",
  "email": "john@example.com",
  "phone": "+971 XX XXX XXXX"
}
```

### GET `/api/conversation/{conversation_id}`
Get conversation history.

## 🔧 Backend Functions

All calculations are performed deterministically by backend functions, often leveraging automatically extracted salary data from uploaded documents:

### `calculate_emi(principal, annual_interest_rate, tenure_years)`
Calculates Equated Monthly Installment using the standard EMI formula. Proactively estimated if loan amount is missing, using user's income.

### `calculate_ltv(property_price)`
Returns maximum loan amount (80% LTV) and required down payment (20%). Triggers upfront cost calculation automatically.

### `calculate_upfront_costs(property_price)`
Calculates upfront costs breakdown: transfer fee (4%), agency fee (2%), misc (1%). Triggered automatically after LTV calculation.

### `rent_vs_buy(monthly_rent, monthly_mortgage, maintenance_fee, monthly_income)`
Compares renting vs buying costs and provides a clear recommendation and opportunity cost analysis. Automatically uses `monthly_income` from uploaded salary slips.

### `VisionService.extract_financial_data(file_path, file_type)`
Locally extracts financial data (basic salary, allowances, deductions, net salary) from uploaded image/PDF salary slips. Includes PII redaction for security.

## 🎨 Frontend Features

- **User Authentication**: Login and Signup pages with enhanced UI
- **User Profile**: Dedicated page for user details and displaying uploaded documents with extracted salary data
- **Upload Salary Slip Page**: Interface for uploading images/PDFs of salary slips, showing extracted data in a `SalarySummaryCard`.
- **SalarySummaryCard Component**: Reusable React component for displaying extracted salary details in a clean, formatted card (AED currency, dynamic allowances, dark mode support).
- **Protected Routes**: AI Advisor chat and profile accessible only after login
- **Streaming Chat Interface**: Real-time message streaming with preserved line breaks and spacing for formatted narratives (e.g., Rent vs Buy).
- **Message History**: Persistent conversation state
- **Loading Indicators**: Visual feedback during API calls
- **Lead Capture Form**: Modal form for collecting user information
- **Responsive Design**: Mobile-first approach with Tailwind CSS
- **Dark Mode Support**: Automatic dark mode detection

## 🧪 Testing

### Test Backend Functions

You can test the backend functions directly:

```python
from backend.utils.math_utils import calculate_emi, calculate_ltv

# Test EMI calculation
emi = calculate_emi(principal=1600000, annual_interest_rate=4.5, tenure_years=25)
print(f"Monthly EMI: AED {emi}")

# Test LTV calculation
ltv = calculate_ltv(property_price=2000000)
print(f"Max Loan: AED {ltv['max_loan']}, Down Payment: AED {ltv['required_down_payment']}")
```

## 📝 Notes

- **Never let LLM do math**: All calculations are performed by backend functions
- **Domain constants**: Never change the constants in `backend/config.py`
- **Error handling**: Comprehensive error handling for invalid inputs
- **Logging**: All errors are logged for debugging

## 🔒 Security Considerations

- **Local PII Redaction**: Sensitive Personally Identifiable Information (IBAN, Name, Bank Account) is detected and redacted locally from uploaded salary slips *before* any data is processed further or sent to the LLM. Raw documents are never exposed to external AI services.
- **Ephemeral Document Handling**: Uploaded salary slip documents are processed using temporary files that are immediately deleted after data extraction. No raw user documents are persistently stored.
- Store API keys in environment variables (never commit to git)
- Use HTTPS in production
- Implement rate limiting for production
- Add authentication/authorization for production use
- Use a proper database instead of in-memory storage for conversations

## ⚠️ Production Considerations

1. Replace in-memory conversation storage with database
2. Add authentication/authorization
3. Implement rate limiting for all endpoints
4. Add monitoring and logging (e.g., Sentry)
5. Use environment-specific configurations
6. Add unit and integration tests
7. Set up CI/CD pipeline
8. Use HTTPS in production
9. Add input validation and sanitization
10. Implement proper error tracking
11. Implement file storage for user documents (e.g., S3, Google Cloud Storage)

## 🚧 Production Deployment

For production deployment:

1. Use a production WSGI server (e.g., Gunicorn)
2. Set up a reverse proxy (e.g., Nginx)
3. Use a proper database (PostgreSQL, MongoDB, etc.)
4. Implement Redis for conversation state management
5. Add monitoring and logging (e.g., Sentry)
6. Set up CI/CD pipeline
7. Use environment-specific configuration files



## 📄 License

This project is provided as-is for the challenge.

## 🤝 Support

For issues or questions, please refer to the project documentation or contact the development team.

