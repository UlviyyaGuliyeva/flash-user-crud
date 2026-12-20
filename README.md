# Flask User CRUD API

Flask ilə hazırlanmış sadə istifadəçi idarəetmə (CRUD) REST API-si.
Məlumatlar yaddaşda (in-memory) saxlanılır.

## Quraşdırma
```bash
git clone <REPO_URL>
cd flask-user-crud
python -m venv venv
# Windows: venv\Scripts\activate
# macOS/Linux: source venv/bin/activate
pip install -r requirements.txt
```

## İşə salmaq
```bash
python app.py
```
Server: http://127.0.0.1:5000

## Endpointlər
| Metod | Endpoint | Təsvir |
|---|---|---|
| POST | /users | Yeni istifadəçi yaradır |
| GET | /users | Bütün istifadəçilər |
| GET | /users/<id> | Tək istifadəçi |
| PUT | /users/<id> | İstifadəçini yeniləyir |
| DELETE | /users/<id> | İstifadəçini silir |

## Test nümunəsi
POST /users üçün nümunə body:
```json
{"name": "Aysel", "email": "aysel@example.com", "age": 20, "role": "student"}
```
Uğurlu cavab: `201 Created`. Email və ya name olmadıqda `400 Bad Request`, mövcud olmayan id üçün `404 Not Found` qaytarılır.
