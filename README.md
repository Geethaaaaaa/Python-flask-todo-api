# Flask To-Do List API

A simple REST API built with Python and Flask.

## How to Run
1. Install Flask:
   ```
   pip install flask
   ```
2. Run the app:
   ```
   python app.py
   ```
3. Open your browser at `http://127.0.0.1:5000`

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | /items | Get all items |
| GET | /items/<id> | Get one item |
| POST | /items | Create new item |
| PUT | /items/<id> | Update an item |
| DELETE | /items/<id> | Delete an item |

## Example POST Request

```json
{
  "name": "Item 3",
  "description": "This is item 3"
}
```