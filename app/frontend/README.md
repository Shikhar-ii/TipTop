# TipTop Frontend

## Setup
1. Install dependencies:
   ```bash
   npm install
   ```

2. Run the development server:
   ```bash
   npm run dev
   ```

3. Open [http://localhost:3000](http://localhost:3000) with your browser.

## Backend
Ensure the FastAPI backend is running on port 8000 and point the frontend to it with `NEXT_PUBLIC_API_URL`:
```bash
cd ../backend
python -m pip install fastapi uvicorn
uvicorn api:app --reload --port 8000
```
