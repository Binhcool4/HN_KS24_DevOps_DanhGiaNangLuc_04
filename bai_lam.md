# Bài làm DevOps – ShopLite

- Họ tên: Triệu Quốc Bình
- Mã sinh viên: B24DTCN082
- Lớp: KS24-CNTT2
- Repository: https://github.com/Binhcool4/HN_KS24_DevOps_DanhGiaNangLuc_04

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `docker compose -f junior/docker-compose.yml up -d --build` báo lỗi `service "web" depends on undefined service "api"` | Trong `junior/docker-compose.yml`, dịch vụ `web` khai báo `depends_on: - api` nhưng tên dịch vụ ứng dụng là `shop` | Đổi `depends_on` của `web` sang `shop` với `condition: service_healthy` | `docker compose -f junior/docker-compose.yml config` |
| 2 | Container `web` lỗi khi mount volume (`not a directory` / `Are you trying to mount a directory onto a file?`) xem bằng `docker compose up` hoặc `docker logs` | Trong `junior/docker-compose.yml`, `web` mount thư mục `./nginx` vào đường dẫn tệp `/etc/nginx/conf.d/default.conf:ro` | Đổi đường dẫn nguồn thành `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` | `docker compose -f junior/docker-compose.yml ps` |
| 3 | `shop` lỗi kết nối DB (`FATAL: database "shoplite" does not exist`) xem bằng `docker compose -f junior/docker-compose.yml logs shop` | `db` đặt `POSTGRES_DB: shop` trong khi `shop` cấu hình `DB_NAME: shoplite` | Đổi `POSTGRES_DB: shoplite` cho khớp với `DB_NAME` của `shop` | `curl -s http://localhost:8085/actuator/health` |
| 4 | Truy cập `http://localhost:8085` trả `502 Bad Gateway` xem bằng `curl -i http://localhost:8085/api/products` và `docker compose logs web` | Trong `junior/nginx/default.conf`, `proxy_pass http://shop:8080;` sai cổng vì `shop` chạy ở cổng `9090` (`SERVER_PORT: "9090"`) | Đổi `proxy_pass http://shop:9090;` trong `junior/nginx/default.conf` | `curl -i http://localhost:8085/api/products` |
| 5 | `shop` có thể khởi động trước khi PostgreSQL sẵn sàng nhận kết nối | `depends_on: - db` chỉ chờ container `db` start chứ chưa chờ PostgreSQL sẵn sàng; thiếu `healthcheck` | Thêm `healthcheck` cho `db` (`pg_isready`) và `shop` (`wget`), dùng `condition: service_healthy` | `docker compose -f junior/docker-compose.yml ps` (cả `db` và `shop` đều `healthy`) |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Trigger sai**: Đổi `on: release: types: [published]` thành `on: push: tags: ['phat-hanh-*']` để chạy khi push tag `phat-hanh-*`.
2. **Thiếu quyền ghi GHCR**: Thêm `packages: write` vào `permissions` để `docker/login-action` và `docker/build-push-action` đẩy được image lên `ghcr.io`.
3. **Thiếu `distribution` ở `setup-java@v4`**: Thêm `distribution: temurin` và `cache: gradle`.
4. **Lệnh `gradlew test` lỗi trên Linux**: Đổi thành `chmod +x ./gradlew && ./gradlew test`.
5. **`push: false` và tên owner viết hoa**: Đổi `push: true`, chuyển `github.repository_owner` sang chữ thường để hợp lệ với GHCR (`ghcr.io/<owner>/shoplite-shop`), tách job `test` và đặt `needs: test` cho job `image`, gắn thêm tag `latest` và truyền `build-args: APP_VERSION=${{ github.ref_name }}`.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Chẩn đoán lỗi trong `junior/docker-compose.yml` và `junior/nginx/default.conf` | Chỉ ra 4 lỗi (sai `POSTGRES_DB`, mount thư mục vào tệp, `depends_on: api`, `proxy_pass` sai cổng 8080) và đề xuất thêm `healthcheck` + `condition: service_healthy` | Giữ toàn bộ phần sửa lỗi và `healthcheck`; dùng `mem_limit: 512m` và `restart: unless-stopped` cho phần nâng cao |
| 2 | Kiểm tra và sửa lỗi `.github/workflows/release.yml` để đẩy image lên GHCR theo tag `phat-hanh-*` | Đổi trigger sang `push.tags`, thêm `packages: write`, `distribution: temurin`, `./gradlew`, `push: true`, chuyển owner sang chữ thường | Giữ và tách riêng job `test` với `needs: test`, thêm tag `latest` và `build-args: APP_VERSION=${{ github.ref_name }}` để đáp ứng phần nâng cao |
