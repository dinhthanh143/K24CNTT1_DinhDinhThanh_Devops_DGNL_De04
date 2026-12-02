# Bài làm DevOps – ShopLite

Họ tên: Đinh Đình Thành
Mã sinh viên: 100976
Lớp: K24CNTT1
Repository: https://github.com/dinhthanh143/K24CNTT1_DinhDinhThanh_Devops_DGNL_De04

## Pha 1 (không dùng AI) – tự đánh dấu phần đã push trước mốc 1

- [x] 4.1.1 Git  - [x] 4.1.2 Nginx  - [x] 4.1.3 PostgreSQL
- [x] 4.2.1 Dockerfile  - [x] 4.2.2 docker-compose  - [x] 4.2.3 CI

## Pha 2 (được dùng AI)

### Báo cáo sự cố hệ thống junior/

| # | Hiện tượng (lỗi gì, xem ở đâu) | Nguyên nhân | Cách sửa | Kiểm chứng bằng lệnh nào |
|---|---|---|---|---|
| 1 | `docker compose up` báo `no such service: api` | Trong `junior/docker-compose.yml`, service `web` khai báo `depends_on: - api` nhưng tên service backend là `shop` | Đổi `depends_on` của `web` sang `shop` với `condition: service_healthy` | `docker compose -f junior/docker-compose.yml config` và `docker compose -f junior/docker-compose.yml up -d --build` |
| 2 | Container `web` lỗi mount volume khi khởi động (`cannot mount directory onto file`, xem qua `docker compose up` / `docker compose logs web`) | Trong `junior/docker-compose.yml`, `web` mount thư mục `./nginx` vào tệp `/etc/nginx/conf.d/default.conf:ro` | Sửa thành mount đúng tệp `./nginx/default.conf:/etc/nginx/conf.d/default.conf:ro` | `docker compose -f junior/docker-compose.yml ps` (trạng thái `web` là `Up`) |
| 3 | `shop` lỗi kết nối DB khi khởi động lần đầu (`FATAL: database "shoplite" does not exist`, xem ở `docker compose logs shop`) | Trong `junior/docker-compose.yml`, `db` đặt `POSTGRES_DB: shop` trong khi `shop` đặt `DB_NAME: shoplite`; đồng thời `depends_on: - db` không chờ Postgres sẵn sàng | Đồng bộ `POSTGRES_DB: ${DB_NAME:-shoplite}`, `POSTGRES_USER: ${DB_USER:-shoplite}` ở `db` và `DB_NAME`/`DB_USER` ở `shop`; thêm `healthcheck` (`pg_isready`) cho `db` và `condition: service_healthy` cho `shop` | `docker compose -f junior/docker-compose.yml ps` (`db` và `shop` đều `healthy`), `curl http://localhost:8085/actuator/health` |
| 4 | Truy cập `http://localhost:8085` trả `502 Bad Gateway` (xem ở `curl -i http://localhost:8085/api/products` và `docker compose logs web`) | Trong `junior/nginx/default.conf`, `proxy_pass` trỏ tới `http://shop:8080`, nhưng `shop` chạy ở cổng `9090` (`SERVER_PORT: "9090"`) | Sửa `proxy_pass http://shop:9090;` trong `junior/nginx/default.conf` | `curl -i http://localhost:8085/api/products` trả `200`, `curl http://localhost:8085/actuator/health` trả `UP` và `db` `UP` |
| 5 | Thiếu `healthcheck` cho `shop`, thiếu `restart` policy và giới hạn bộ nhớ cho `shop` | `junior/docker-compose.yml` chưa cấu hình `healthcheck` cho `shop`, chưa có `restart: unless-stopped` và `mem_limit` | Thêm `healthcheck` bằng `wget -q -O /dev/null http://localhost:9090/actuator/health`, thêm `restart: unless-stopped` cho cả 3 service và `mem_limit: 512m` cho `shop` | `docker compose -f junior/docker-compose.yml ps` (`healthy`), `docker inspect` kiểm tra `RestartPolicy` và `Memory` |

### Pipeline phát hành (release.yml): lỗi đã sửa

1. **Sai trigger (`on`)**: Đang dùng `on: release: types: [published]` nên khi push tag `phat-hanh-*` workflow không chạy. Đã sửa thành `on: push: tags: ['phat-hanh-*']`.
2. **Thiếu quyền đẩy package (`permissions`)**: Chỉ có `contents: read`, thiếu `packages: write` nên không đẩy được image lên GHCR. Đã thêm `packages: write`.
3. **Lỗi bước `setup-java@v4` và chạy `gradlew`**: `setup-java@v4` thiếu tham số `distribution: temurin`; bước `Test` gọi `gradlew test` trực tiếp trên Linux sẽ lỗi `command not found` / `Permission denied`. Đã thêm `distribution: temurin`, `cache: gradle`, `chmod +x gradlew` và chạy `./gradlew test --no-daemon`.
4. **Không đẩy image và tên owner có thể viết hoa**: `docker/build-push-action@v6` đang đặt `push: false`, và `github.repository_owner` cần ép chữ thường cho GHCR. Đã chuyển `push: true`, chuẩn hóa lowercase cho `owner`, gắn cả tag `${{ github.ref_name }}` và `latest`.
5. **Chỉ đẩy khi test xanh & gắn `APP_VERSION` đúng tên tag (4.3.4 c, d)**: Tách job `test` và job `image` với `needs: test`; thêm `ARG APP_VERSION=dev` / `ENV APP_VERSION=${APP_VERSION}` vào `app/Dockerfile` và truyền `build-args: APP_VERSION=${{ github.ref_name }}` trong `release.yml` để `GET /api/version` trả đúng tên tag.

### Nhật ký dùng AI

| # | Bạn hỏi AI điều gì | AI gợi ý gì | Bạn giữ / sửa / bỏ, vì sao |
|---|---|---|---|
| 1 | Chẩn đoán lỗi `junior/docker-compose.yml` và `junior/nginx/default.conf` | AI chỉ ra 4 lỗi chính: `depends_on: api`, mount thư mục `./nginx` vào tệp `default.conf`, lệch `POSTGRES_DB` (`shop` vs `shoplite`), và Nginx `proxy_pass` sai cổng (`8080` vs `9090`); gợi ý thêm `healthcheck` dùng `curl` cho `shop` | **Giữ** các phân tích và sửa lỗi cấu hình; **sửa** `healthcheck` của `shop` từ `curl` sang `wget -q -O /dev/null` vì base image `eclipse-temurin:17-jre-alpine` không cài sẵn `curl` mà có sẵn `wget` |
| 2 | Cách giới hạn bộ nhớ cho `shop` và cấu hình biến môi trường khi chấm tự động | AI gợi ý dùng `deploy.resources.limits.memory` và giữ nguyên `POSTGRES_DB: shoplite` cố định | **Sửa**: dùng `mem_limit: 512m` để `docker compose up` áp dụng trực tiếp không cần Swarm mode; dùng `${DB_NAME:-shoplite}` và `${DB_USER:-shoplite}` để tương thích cả `.env.example` mặc định lẫn `.env` tùy chỉnh của máy chấm |
| 3 | Sửa `.github/workflows/release.yml` để chạy khi push tag `phat-hanh-*`, test xanh mới push, có tag `latest` và `/api/version` trả đúng tên tag | AI gợi ý đổi trigger sang `push.tags`, thêm `packages: write`, tách job `test` -> `image` (`needs: test`), thêm `build-args: APP_VERSION=${{ github.ref_name }}` và `ARG/ENV APP_VERSION` trong `app/Dockerfile` | **Giữ** toàn bộ vì khớp yêu cầu 4.3.2 và 4.3.4 c, d; đảm bảo biến `APP_VERSION` ở `junior/docker-compose.yml` vẫn ghi đè được khi chạy runtime |
