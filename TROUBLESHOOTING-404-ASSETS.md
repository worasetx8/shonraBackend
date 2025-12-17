ห้ามลบ
# Troubleshooting: 404 Error สำหรับ Assets Files

## ปัญหาที่พบบ่อย

เมื่อ deploy หรือ rebuild backend-admin จะพบ error:

```
GET https://shonra.com/backoffice/assets/index-xxx.js net::ERR_ABORTED 404 (Not Found)
GET https://shonra.com/backoffice/assets/index-xxx.css net::ERR_ABORTED 404 (Not Found)
```

หรือ

```
Failed to load module script: Expected a JavaScript-or-Wasm module script but the server responded with a MIME type of "text/html"
```

---

## สาเหตุหลัก

### 1. **nginx-proxy config ไม่ match path ถูกต้อง**

- Location directive ต้องมี trailing slash: `location /backoffice/assets/`
- `proxy_pass` ต้องไม่มี path เพื่อให้ forward URI เต็ม: `proxy_pass http://$backend_admin;`

### 2. **backend-admin nginx config ไม่ถูกต้อง**

- ต้องใช้ `alias` directive สำหรับ static assets
- ต้อง config MIME types ให้ถูกต้อง

### 3. **Cloudflare cache HTML เก่า**

- Cloudflare cache response เก่าที่ return HTML แทน JS
- ต้อง purge cache หลังจาก deploy

### 4. **Browser cache HTML เก่า**

- Browser cache HTML page ที่มี script tags เก่า
- ต้อง clear cache และ hard refresh

---

## วิธีแก้ไขทีละขั้นตอน

### Step 1: เช็คว่า nginx config ถูกต้อง

#### nginx-proxy (d:\iam\n8n-project\website\shonra\backend\nginx-proxy.conf)

```nginx
location /backoffice/assets/ {
    set $backend_admin backend-admin:5173;
    proxy_pass http://$backend_admin;  # ไม่มี path ต่อท้าย
    proxy_http_version 1.1;
    proxy_set_header Host $host;
    proxy_set_header X-Real-IP $remote_addr;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto https;
    proxy_set_header X-Forwarded-Ssl on;

    expires 1y;
    add_header Cache-Control "public, immutable";
}
```

**สำคัญ:**

- ต้องมี trailing slash `/` ใน `location /backoffice/assets/`
- `proxy_pass` ต้องเป็น `http://$backend_admin` เท่านั้น ไม่ต่อ path

#### backend-admin Dockerfile

```dockerfile
RUN echo 'server { \
    listen 5173; \
    server_name localhost; \
    root /usr/share/nginx/html; \
    \
    types { \
        text/html html htm; \
        text/css css; \
        application/javascript js mjs; \
        application/json json; \
        image/svg+xml svg; \
        image/png png; \
        image/jpeg jpg jpeg; \
        image/gif gif; \
        image/webp webp; \
    } \
    default_type application/octet-stream; \
    \
    location /backoffice/assets/ { \
        alias /usr/share/nginx/html/assets/; \
        add_header Cache-Control "public, max-age=31536000, immutable"; \
        try_files $uri =404; \
    } \
    \
    location /backoffice/ { \
        try_files $uri $uri/ /index.html; \
    } \
    }' > /etc/nginx/conf.d/default.conf
```

**สำคัญ:**

- ต้องมี MIME types configuration
- ใช้ `alias` directive สำหรับ assets
- `alias` ต้องชี้ไปที่ `/usr/share/nginx/html/assets/` (ไม่มี backoffice)

---

### Step 2: Rebuild และ Restart Containers

```bash
cd d:\iam\n8n-project\website\shonra\backend

# Rebuild backend-admin
docker-compose build --no-cache backend-admin
docker-compose up -d --force-recreate backend-admin

# Rebuild nginx-proxy
docker-compose build --no-cache nginx-proxy
docker-compose up -d --force-recreate nginx-proxy
```

---

### Step 3: ตรวจสอบว่า Config ถูกต้อง

```bash
# เช็ค nginx-proxy config
docker exec shonra-nginx-proxy cat /etc/nginx/conf.d/default.conf | grep -A 20 "location /backoffice/assets"

# เช็ค backend-admin config
docker exec shonra-backend-admin cat /etc/nginx/conf.d/default.conf

# เช็คว่ามีไฟล์ assets
docker exec shonra-backend-admin ls -la /usr/share/nginx/html/assets/

# ทดสอบว่า nginx-proxy เข้าถึง backend-admin ได้
docker exec shonra-nginx-proxy curl -I http://backend-admin:5173/backoffice/assets/index-xxx.js
# ต้องได้ Content-Type: application/javascript
```

---

### Step 4: Purge Cloudflare Cache

1. เข้า Cloudflare Dashboard → shonra.com
2. Caching → Configuration
3. คลิก "Purge Everything"
4. รอ 30 วินาที

หรือใช้ curl test:

```bash
curl -I https://shonra.com/backoffice/assets/index-xxx.js
# ต้องได้ content-type: application/javascript (ไม่ใช่ text/html)
```

---

### Step 5: Clear Browser Cache

**วิธีที่ 1: Clear ผ่าน DevTools**

1. กด F12 เปิด DevTools
2. ไปที่ Application tab
3. Clear storage → Clear site data
4. ปิด DevTools
5. Hard refresh: Ctrl+Shift+R

**วิธีที่ 2: Clear ผ่าน Settings**

1. กด Ctrl+Shift+Delete
2. เลือก "Cached images and files" + "Cookies and other site data"
3. Time range: "All time"
4. Clear data

**วิธีที่ 3: ใช้ Incognito Mode**

1. กด Ctrl+Shift+N
2. เปิด https://shonra.com/backoffice/

---

## วิธี Debug เมื่อเจอปัญหา

### 1. ดู Logs

```bash
# nginx-proxy logs
docker logs shonra-nginx-proxy --tail 50

# backend-admin logs
docker logs shonra-backend-admin --tail 50
```

ต้องเห็น request ไปที่ `/backoffice/assets/xxx.js` และ return status 200

### 2. Test การเชื่อมต่อ

```bash
# Test จาก nginx-proxy ไป backend-admin
docker exec shonra-nginx-proxy curl -I http://backend-admin:5173/backoffice/assets/index-xxx.js
# Expected: HTTP/1.1 200 OK, Content-Type: application/javascript

# Test จาก localhost (ต้องใช้ Host header)
docker exec shonra-nginx-proxy curl -H "Host: shonra.com" -I http://localhost:80/backoffice/assets/index-xxx.js
# Expected: HTTP/1.1 200 OK

# Test ผ่าน Cloudflare
curl -I https://shonra.com/backoffice/assets/index-xxx.js
# Expected: content-type: application/javascript (ไม่ใช่ text/html)
```

### 3. เช็คว่าไฟล์อยู่ใน Container

```bash
# List ไฟล์ใน backend-admin
docker exec shonra-backend-admin ls -la /usr/share/nginx/html/
docker exec shonra-backend-admin ls -la /usr/share/nginx/html/assets/

# ดู index.html ว่า reference ไฟล์ไหน
docker exec shonra-backend-admin cat /usr/share/nginx/html/index.html | grep script
```

---

## Checklist การแก้ปัญหา

- [ ] nginx-proxy config: `location /backoffice/assets/` มี trailing slash
- [ ] nginx-proxy config: `proxy_pass http://$backend_admin;` ไม่มี path
- [ ] backend-admin Dockerfile: มี MIME types config
- [ ] backend-admin Dockerfile: ใช้ `alias /usr/share/nginx/html/assets/`
- [ ] Rebuild backend-admin container
- [ ] Rebuild nginx-proxy container
- [ ] ไฟล์อยู่ใน `/usr/share/nginx/html/assets/` ถูกต้อง
- [ ] Test curl จาก nginx-proxy → backend-admin ได้ 200 + application/javascript
- [ ] Test curl ผ่าน Cloudflare ได้ application/javascript (ไม่ใช่ text/html)
- [ ] Purge Cloudflare cache
- [ ] Clear browser cache
- [ ] Hard refresh (Ctrl+Shift+R) หรือใช้ Incognito

---

## ไฟล์ที่เกี่ยวข้อง

1. `nginx-proxy.conf` - nginx reverse proxy configuration
2. `Dockerfile` - backend-admin build และ nginx config
3. `docker-compose.yml` - container orchestration
4. `vite.config.ts` - Vite build configuration (base path)

---

## หมายเหตุ

- ปัญหานี้มักเกิดหลังจาก rebuild หรือ deploy ใหม่
- สาเหตุหลักคือ Cloudflare และ browser cache HTML เก่า
- การ purge cache ทั้ง Cloudflare และ browser เป็นสิ่งจำเป็น
- ถ้าเจอ `text/html` แทน `application/javascript` แสดงว่ายัง cache HTML อยู่
- ควรเช็ค logs และทำการ test ทีละขั้นตอนจากด้านใน (container) ไปด้านนอก (Cloudflare)
