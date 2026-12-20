# ERP Discuss Student

## Chay moi truong
1. Cai Docker Desktop (bat WSL2), mo len cho den khi Engine running.
2. Copy config/odoo.conf.example thanh config/odoo.conf, doi admin_passwd.
3. docker compose up -d
4. Mo http://localhost:8069, tao database, kich hoat app "ERP Discuss Student".

## Dung / xoa
- Dung: docker compose down
- Xoa sach du lieu: docker compose down -v

## Quy trinh git
- Lam tren fork, nhanh feature/<ten-task>.
- Chi Leader push/merge vao repo goc.
- Khong commit mat khau, .env, config/odoo.conf, dataset, model lon.