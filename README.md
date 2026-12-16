python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # fill it in
export $(grep -v '^#' .env | xargs)
uvicorn main:app --reload
curl -X POST localhost:8000/ask -H "x-app-token: $APP_TOKEN" -H "Content-Type: application/python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp .env.example .env   # fill it in
export $(grep -v '^#' .env | xargs)
uvicorn main:app --reload
curl -X POST localhost:8000/ask -H "x-app-token: $APP_TOKEN" -H "Content-Type: application/json" -d '{"message":"Γεια σου Jarvis"}'json" -d '{"message":"Γεια σου Jarvis"}'
