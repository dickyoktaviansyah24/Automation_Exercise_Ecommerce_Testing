# API Testing Odoo 17: Post Login Invalid
**Skenario:** Login Invalid

**Request:** `POST {{url}}/jsonrpc`

**Expected:** login invalid (`result: 400 message: "Bad request, email or password parameter is missing in POST request."`)

**Status:** Pass

## Bukti

1. Apa yang diuji
Ecommerce > Login > Login Invalid

2. Dikirim ke mana
POST   {{url}}/jsonrpc

3. Hasilnya
 <img width="960" height="540" alt="image" src="https://github.com/user-attachments/assets/abba6029-7d21-4f54-b503-6dba073f45ff" />
