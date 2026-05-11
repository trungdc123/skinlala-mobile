curl 'https://skinlala.digital-free.store/api/v1/auth/login' \
  -H 'accept: */*' \
  -H 'accept-language: vi-VN,vi;q=0.9,fr-FR;q=0.8,fr;q=0.7,en-US;q=0.6,en;q=0.5' \
  -H 'content-type: application/json' \
  -H 'origin: https://skinlala.digital-free.store' \
  -H 'priority: u=1, i' \
  -H 'referer: https://skinlala.digital-free.store/reports/payment-methods' \
  -H 'sec-ch-ua: "Google Chrome";v="147", "Not.A/Brand";v="8", "Chromium";v="147"' \
  -H 'sec-ch-ua-mobile: ?0' \
  -H 'sec-ch-ua-platform: "macOS"' \
  -H 'sec-fetch-dest: empty' \
  -H 'sec-fetch-mode: cors' \
  -H 'sec-fetch-site: same-origin' \
  -H 'user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/147.0.0.0 Safari/537.36' \
  --data-raw '{"username":"tk_qlcn","password":"Tkmanager@123"}'
  
curl 'https://skinlala.digital-free.store/api/v1/sales/orders?start_date=2026-04-26&end_date=2026-04-26&page=1&limit=20' \
  -H 'accept: */*' \
  -H 'accept-language: vi-VN,vi;q=0.9,fr-FR;q=0.8,fr;q=0.7,en-US;q=0.6,en;q=0.5' \
  -H 'authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo1NSwicm9sZSI6ImJyYW5jaF9tYW5hZ2VyIiwiZXhwIjoxNzc3MzAyMjk1LCJpYXQiOjE3NzcyMTU4OTV9.O_cWuQgMwo76w2k3E-JO_JKz_Le6U_-kXZuYfkttwyo' \
  -H 'content-type: application/json' \
  -H 'priority: u=1, i' \
  -H 'referer: https://skinlala.digital-free.store/sales/orders' \
  -H 'sec-ch-ua: "Google Chrome";v="147", "Not.A/Brand";v="8", "Chromium";v="147"' \
  -H 'sec-ch-ua-mobile: ?0' \
  -H 'sec-ch-ua-platform: "macOS"' \
  -H 'sec-fetch-dest: empty' \
  -H 'sec-fetch-mode: cors' \
  -H 'sec-fetch-site: same-origin' \
  -H 'user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/147.0.0.0 Safari/537.36' \
  -H 'x-branch-id: 28'

curl 'https://skinlala.digital-free.store/api/v1/internal-purchase-orders?page=1&limit=20' \
  -H 'accept: */*' \
  -H 'accept-language: vi-VN,vi;q=0.9,fr-FR;q=0.8,fr;q=0.7,en-US;q=0.6,en;q=0.5' \
  -H 'authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo1NSwicm9sZSI6ImJyYW5jaF9tYW5hZ2VyIiwiZXhwIjoxNzc3MzAyMjk1LCJpYXQiOjE3NzcyMTU4OTV9.O_cWuQgMwo76w2k3E-JO_JKz_Le6U_-kXZuYfkttwyo' \
  -H 'content-type: application/json' \
  -H 'priority: u=1, i' \
  -H 'referer: https://skinlala.digital-free.store/internal-purchase-orders' \
  -H 'sec-ch-ua: "Google Chrome";v="147", "Not.A/Brand";v="8", "Chromium";v="147"' \
  -H 'sec-ch-ua-mobile: ?0' \
  -H 'sec-ch-ua-platform: "macOS"' \
  -H 'sec-fetch-dest: empty' \
  -H 'sec-fetch-mode: cors' \
  -H 'sec-fetch-site: same-origin' \
  -H 'user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/147.0.0.0 Safari/537.36' \
  -H 'x-branch-id: 28'

  curl 'https://skinlala.digital-free.store/api/v1/products?page=1&per_page=10&search=m%E1%BB%B9' \
  -H 'accept: */*' \
  -H 'accept-language: vi-VN,vi;q=0.9,fr-FR;q=0.8,fr;q=0.7,en-US;q=0.6,en;q=0.5' \
  -H 'authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo1NSwicm9sZSI6ImJyYW5jaF9tYW5hZ2VyIiwiZXhwIjoxNzc3MzAyMjk1LCJpYXQiOjE3NzcyMTU4OTV9.O_cWuQgMwo76w2k3E-JO_JKz_Le6U_-kXZuYfkttwyo' \
  -H 'content-type: application/json' \
  -H 'priority: u=1, i' \
  -H 'referer: https://skinlala.digital-free.store/products' \
  -H 'sec-ch-ua: "Google Chrome";v="147", "Not.A/Brand";v="8", "Chromium";v="147"' \
  -H 'sec-ch-ua-mobile: ?0' \
  -H 'sec-ch-ua-platform: "macOS"' \
  -H 'sec-fetch-dest: empty' \
  -H 'sec-fetch-mode: cors' \
  -H 'sec-fetch-site: same-origin' \
  -H 'user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/147.0.0.0 Safari/537.36' \
  -H 'x-branch-id: 28'

  curl 'https://skinlala.digital-free.store/api/v1/reports/sales-by-product?start_date=2026-04-26&end_date=2026-04-26&branch_id=28&limit=100&sort_by=quantity_sold' \
  -H 'accept: */*' \
  -H 'accept-language: vi-VN,vi;q=0.9,fr-FR;q=0.8,fr;q=0.7,en-US;q=0.6,en;q=0.5' \
  -H 'authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo1NSwicm9sZSI6ImJyYW5jaF9tYW5hZ2VyIiwiZXhwIjoxNzc3MzAyMjk1LCJpYXQiOjE3NzcyMTU4OTV9.O_cWuQgMwo76w2k3E-JO_JKz_Le6U_-kXZuYfkttwyo' \
  -H 'content-type: application/json' \
  -H 'priority: u=1, i' \
  -H 'referer: https://skinlala.digital-free.store/reports/product-sales' \
  -H 'sec-ch-ua: "Google Chrome";v="147", "Not.A/Brand";v="8", "Chromium";v="147"' \
  -H 'sec-ch-ua-mobile: ?0' \
  -H 'sec-ch-ua-platform: "macOS"' \
  -H 'sec-fetch-dest: empty' \
  -H 'sec-fetch-mode: cors' \
  -H 'sec-fetch-site: same-origin' \
  -H 'user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/147.0.0.0 Safari/537.36' \
  -H 'x-branch-id: 28'

  curl 'https://skinlala.digital-free.store/api/v1/reports/sales-summary?start_date=2026-04-26&end_date=2026-04-26&branch_id=28&group_by=daily' \
  -H 'accept: */*' \
  -H 'accept-language: vi-VN,vi;q=0.9,fr-FR;q=0.8,fr;q=0.7,en-US;q=0.6,en;q=0.5' \
  -H 'authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo1NSwicm9sZSI6ImJyYW5jaF9tYW5hZ2VyIiwiZXhwIjoxNzc3MzAyMjk1LCJpYXQiOjE3NzcyMTU4OTV9.O_cWuQgMwo76w2k3E-JO_JKz_Le6U_-kXZuYfkttwyo' \
  -H 'content-type: application/json' \
  -H 'priority: u=1, i' \
  -H 'referer: https://skinlala.digital-free.store/reports/sales-summary' \
  -H 'sec-ch-ua: "Google Chrome";v="147", "Not.A/Brand";v="8", "Chromium";v="147"' \
  -H 'sec-ch-ua-mobile: ?0' \
  -H 'sec-ch-ua-platform: "macOS"' \
  -H 'sec-fetch-dest: empty' \
  -H 'sec-fetch-mode: cors' \
  -H 'sec-fetch-site: same-origin' \
  -H 'user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/147.0.0.0 Safari/537.36' \
  -H 'x-branch-id: 28'

  curl 'https://skinlala.digital-free.store/api/v1/reports/sales-by-customer?start_date=2026-04-26&end_date=2026-04-26&branch_id=28&limit=50&sort_by=total_spent' \
  -H 'accept: */*' \
  -H 'accept-language: vi-VN,vi;q=0.9,fr-FR;q=0.8,fr;q=0.7,en-US;q=0.6,en;q=0.5' \
  -H 'authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo1NSwicm9sZSI6ImJyYW5jaF9tYW5hZ2VyIiwiZXhwIjoxNzc3MzAyMjk1LCJpYXQiOjE3NzcyMTU4OTV9.O_cWuQgMwo76w2k3E-JO_JKz_Le6U_-kXZuYfkttwyo' \
  -H 'content-type: application/json' \
  -H 'priority: u=1, i' \
  -H 'referer: https://skinlala.digital-free.store/reports/customer-sales' \
  -H 'sec-ch-ua: "Google Chrome";v="147", "Not.A/Brand";v="8", "Chromium";v="147"' \
  -H 'sec-ch-ua-mobile: ?0' \
  -H 'sec-ch-ua-platform: "macOS"' \
  -H 'sec-fetch-dest: empty' \
  -H 'sec-fetch-mode: cors' \
  -H 'sec-fetch-site: same-origin' \
  -H 'user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/147.0.0.0 Safari/537.36' \
  -H 'x-branch-id: 28'
  curl 'https://skinlala.digital-free.store/api/v1/reports/hourly-trends?start_date=2026-04-26&end_date=2026-04-26&branch_id=28' \
  -H 'accept: */*' \
  -H 'accept-language: vi-VN,vi;q=0.9,fr-FR;q=0.8,fr;q=0.7,en-US;q=0.6,en;q=0.5' \
  -H 'authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo1NSwicm9sZSI6ImJyYW5jaF9tYW5hZ2VyIiwiZXhwIjoxNzc3MzAyMjk1LCJpYXQiOjE3NzcyMTU4OTV9.O_cWuQgMwo76w2k3E-JO_JKz_Le6U_-kXZuYfkttwyo' \
  -H 'content-type: application/json' \
  -H 'priority: u=1, i' \
  -H 'referer: https://skinlala.digital-free.store/reports/hourly-trends' \
  -H 'sec-ch-ua: "Google Chrome";v="147", "Not.A/Brand";v="8", "Chromium";v="147"' \
  -H 'sec-ch-ua-mobile: ?0' \
  -H 'sec-ch-ua-platform: "macOS"' \
  -H 'sec-fetch-dest: empty' \
  -H 'sec-fetch-mode: cors' \
  -H 'sec-fetch-site: same-origin' \
  -H 'user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/147.0.0.0 Safari/537.36' \
  -H 'x-branch-id: 28'

  curl 'https://skinlala.digital-free.store/api/v1/reports/payment-methods?start_date=2026-04-26&end_date=2026-04-26&branch_id=28' \
  -H 'accept: */*' \
  -H 'accept-language: vi-VN,vi;q=0.9,fr-FR;q=0.8,fr;q=0.7,en-US;q=0.6,en;q=0.5' \
  -H 'authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VyX2lkIjo1NSwicm9sZSI6ImJyYW5jaF9tYW5hZ2VyIiwiZXhwIjoxNzc3MzAyMjk1LCJpYXQiOjE3NzcyMTU4OTV9.O_cWuQgMwo76w2k3E-JO_JKz_Le6U_-kXZuYfkttwyo' \
  -H 'content-type: application/json' \
  -H 'priority: u=1, i' \
  -H 'referer: https://skinlala.digital-free.store/reports/payment-methods' \
  -H 'sec-ch-ua: "Google Chrome";v="147", "Not.A/Brand";v="8", "Chromium";v="147"' \
  -H 'sec-ch-ua-mobile: ?0' \
  -H 'sec-ch-ua-platform: "macOS"' \
  -H 'sec-fetch-dest: empty' \
  -H 'sec-fetch-mode: cors' \
  -H 'sec-fetch-site: same-origin' \
  -H 'user-agent: Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/147.0.0.0 Safari/537.36' \
  -H 'x-branch-id: 28'