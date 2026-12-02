# Hướng dẫn ôn bài DevOps ShopLite

> Tài liệu ôn tập theo đề mẫu. Hãy tự gõ lại lệnh và hiểu ý nghĩa trước khi dùng. Trong bài thi thật, tuân thủ quy định AI/tài liệu của giám thị; theo đề này Pha 1 là AI-0.

## 0. Chuẩn bị VS Code Terminal và nguyên tắc làm bài

Tài liệu này dùng VS Code trên Windows với terminal **Git Bash**. Cài Git for Windows, Docker Desktop (đã bật Linux containers và đang chạy), Java JDK 17 và VS Code. Trong VS Code mở Terminal > Select Default Profile > Git Bash, sau đó mở terminal mới. Mọi lệnh bên dưới chạy trong terminal đó tại thư mục repo, trừ khi ghi rõ thư mục khác. Docker Desktop thay cho Docker daemon của Codespaces. Nếu dùng PowerShell thay vì Git Bash, các lệnh `cp`/`sh`/`./gradlew` cần đổi tương ứng; để tránh khác biệt, hãy dùng Git Bash.

1. Tạo repository GitHub **rỗng** theo đúng tên giám thị yêu cầu. Không tạo README/license sẵn.
2. Từ thư mục chứa `shoplite.bundle`, clone bundle để giữ lịch sử commit:

   ```sh
   git clone shoplite.bundle shoplite
   cd shoplite
   git branch --track feature/bao-cao origin/feature/bao-cao
   git remote set-url origin https://github.com/<tai-khoan>/<repo>.git
   git push -u origin main feature/bao-cao
   ```

3. Mở thư mục repository bằng VS Code (File > Open Folder), chọn nhánh `main`, mở Terminal > New Terminal và kiểm tra `git status`, `docker version`, `java -version`. Trên Windows, chọn **Git Bash** làm profile terminal để dùng nhất quán các lệnh `sh`, `./gradlew`, `cp`, `curl` trong tài liệu.
4. Chia việc theo mốc: làm và push phần Intern/Fresher trước phút 90; phần Junior trước phút 150. Commit từng phần, đừng để tới cuối mới push.
5. Không sửa Java, `.devcontainer`, `intern/site`. Không commit `.env` thật. Dùng `.env.example` cho giá trị mẫu.

## 1. Git – merge, conflict, revert, ignore, tag

### 1.1 Merge nhánh feature vào main

```sh
git switch main
git status
git merge --no-ff feature/bao-cao
```

Nếu merge báo conflict, mở `CHANGELOG.md`. Xóa các dấu `<<<<<<<`, `=======`, `>>>>>>>`, giữ lại nội dung mới của **cả hai nhánh**, lưu file, rồi:

```sh
git add CHANGELOG.md
git commit
```

Kiểm tra merge commit và nội dung:

```sh
git log --oneline --graph --decorate -8
git diff HEAD~1 HEAD -- CHANGELOG.md
```

### 1.2 Revert commit đã tắt test

Tìm commit bằng nội dung thông điệp:

```sh
git log --oneline --all --grep="Tạm tắt test cho build nhanh"
```

Dùng mã commit tìm được (không đoán mã):

```sh
git revert <ma-commit>
```

Nếu Git mở editor, lưu và đóng để hoàn tất. Kiểm tra test không còn bị vô hiệu hóa rồi chạy:

```sh
cd app && ./gradlew test
cd ..
```

`revert` tạo commit đảo ngược, giữ nguyên lịch sử; không dùng reset/force push cho yêu cầu này.

### 1.3 Ngừng theo dõi `.env`

Thêm dòng `.env` vào `.gitignore` để bỏ qua mọi tệp có tên đó trong repo. Sau đó:

```sh
git rm --cached .env
git add .gitignore
git commit -m "Ignore local environment file"
git status --short
```

`--cached` bỏ tệp khỏi Git nhưng giữ bản cục bộ. Đừng `git add .env` lại. Dù mật khẩu đã bị bỏ khỏi commit mới, lịch sử cũ vẫn còn; đề yêu cầu không viết lại lịch sử.

### 1.4 Tag mốc Intern

Sau khi hoàn tất a–d và commit hết thay đổi:

```sh
git status
git tag -a v1.0.0 -m "Hoan thanh muc Intern Git"
git show --stat v1.0.0
git push origin main
git push origin v1.0.0
```

Tag phải trỏ vào commit chứa tất cả thay đổi Git nêu trên.

## 2. Script Docker cho tầng Intern

Hai script chạy từ thư mục gốc, vì vậy dùng đường dẫn `intern/site`.

### 2.1 `intern/run_nginx.sh`

Tạo script shell có các bước: xóa container cũ cùng tên nếu có; chạy `nginx:1.27-alpine` nền, đặt tên `web-tinh`, restart `unless-stopped`, map cổng máy `8081` tới cổng container `80`, mount `$(pwd)/intern/site` vào `/usr/share/nginx/html:ro`.

Khung tham khảo:

```sh
#!/bin/sh
set -eu
docker rm -f web-tinh >/dev/null 2>&1 || true
docker run -d \
  --name web-tinh \
  --restart unless-stopped \
  -p 8081:80 \
  -v "$(pwd)/intern/site:/usr/share/nginx/html:ro" \
  nginx:1.27-alpine
```

### 2.2 `intern/run_db.sh`

Tạo script tương tự, xóa container cũ `db-thu`; chạy `postgres:16-alpine` với DB/user/password đề bài yêu cầu, map `5433:5432`, volume có tên `pgdata-thu` tại `/var/lib/postgresql/data`, và restart `unless-stopped`.

```sh
#!/bin/sh
set -eu
docker rm -f db-thu >/dev/null 2>&1 || true
docker run -d \
  --name db-thu \
  --restart unless-stopped \
  -e POSTGRES_DB=shoplite \
  -e POSTGRES_USER=shoplite \
  -e POSTGRES_PASSWORD=thu123 \
  -p 5433:5432 \
  -v pgdata-thu:/var/lib/postgresql/data \
  postgres:16-alpine
```

Lưu ý đây là mật khẩu thực hành theo đề mẫu, không áp dụng mật khẩu này cho dịch vụ thật.

### 2.3 Kiểm tra script và chạy lại lần hai

```sh
sh intern/run_nginx.sh
sh intern/run_db.sh
curl -I http://localhost:8081
docker ps --filter name=web-tinh --filter name=db-thu
docker inspect web-tinh
docker inspect db-thu
```

Chạy lại cả hai script để xác nhận idempotent. Xác minh trong `docker inspect` có mount read-only, port mapping và restart policy đúng.

## 3. Dockerfile nhiều giai đoạn (`app/Dockerfile`)

Mục tiêu: build jar bằng Gradle + JDK 17, image chạy chỉ có JRE 17 và jar, chạy user thường.

Ví dụ mẫu để hiểu cấu trúc (đối chiếu tên jar thực tế trong `app/build/libs`):

```dockerfile
FROM gradle:8.7-jdk17 AS build
WORKDIR /src
COPY --chown=gradle:gradle . .
RUN sed -i 's/\r$//' gradlew && chmod +x gradlew
RUN ./gradlew --no-daemon bootJar

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
RUN addgroup -S shoplite && adduser -S shoplite -G shoplite
COPY --from=build --chown=shoplite:shoplite /src/build/libs/*.jar /app/shoplite.jar
USER shoplite
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
```

Trên Windows không cần `chmod`; Docker build chạy wrapper trong image Linux. Đảm bảo thư mục `app` có file `gradlew` và `gradle/wrapper`. Build context theo đề là thư mục `app`, nên trong Dockerfile đường dẫn jar tính từ `/src`, không phải `/src/app`.

Kiểm tra:

```sh
docker build -t shoplite app
docker image ls shoplite
docker image inspect shoplite --format '{{.Config.User}}'
docker run -d --name shoplite-local -p 8080:8080 -e SPRING_PROFILES_ACTIVE=local shoplite
curl -v http://127.0.0.1:8080/actuator/health
docker rm -f shoplite-local
```

Đảm bảo `User` không rỗng/không phải `0`, health trả `UP`, image dưới 350 MB. Chỉ copy jar từ stage build sang stage runtime; như vậy image cuối không chứa JDK, Gradle hay source.

## 4. Docker Compose ở thư mục gốc

Tạo `.env.example` đúng 4 khóa, ví dụ:

```dotenv
DB_NAME=shoplite
DB_USER=shoplite
DB_PASSWORD=doi-mat-khau-mau
APP_PORT=8080
```

Tạo `.env` cục bộ bằng `cp .env.example .env`, sau đó chỉ sửa `.env` nếu cần. Kiểm tra `.env` nằm trong `.gitignore`.

Compose cần có hai service:

- `db`: image `postgres:16-alpine`, cấu hình `POSTGRES_DB/USER/PASSWORD` từ biến `${DB_*}`, volume named, network nội bộ.
- `app`: build context `./app`, `DB_HOST=db`, `DB_PORT=5432`, các biến DB truyền vào từ `.env`, cổng `${APP_PORT}:8080`, `depends_on` db, restart policy.

Khung tham khảo:

```yaml
services:
  db:
    image: postgres:16-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${DB_NAME}
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    volumes:
      - shoplite-db:/var/lib/postgresql/data
    networks: [shoplite-net]

  app:
    build: ./app
    restart: on-failure
    environment:
      DB_HOST: db
      DB_PORT: 5432
      DB_NAME: ${DB_NAME}
      DB_USER: ${DB_USER}
      DB_PASSWORD: ${DB_PASSWORD}
    ports:
      - "${APP_PORT}:8080"
    depends_on: [db]
    networks: [shoplite-net]

volumes:
  shoplite-db:

networks:
  shoplite-net:
```

Chạy/kiểm tra:

```sh
cp .env.example .env
docker compose config
docker compose up -d --build
docker compose ps
curl -i http://localhost:8080/actuator/health
```

Tạo sản phẩm bằng `POST /api/products` với JSON `{"name":"Bút bi","price":5000}`, kiểm tra danh sách, rồi:

```sh
docker compose down
docker compose up -d
curl http://localhost:8080/api/products
```

Dữ liệu phải còn vì `down` không xóa named volume. Không dùng `down -v` khi muốn kiểm tra lưu bền.

> `depends_on` dạng ngắn chỉ sắp thứ tự khởi động, không đảm bảo PostgreSQL đã sẵn sàng. Ở tầng Junior hãy dùng healthcheck và `condition: service_healthy`.

## 5. CI GitHub Actions (`.github/workflows/ci.yml`)

Workflow chạy khi push lên `main` và khi mở/cập nhật pull request vào `main`. Các bước cốt lõi: checkout, setup Java 17, cache Gradle, test, tạo jar, upload jar artifact.

Ví dụ:

```yaml
name: CI
on:
  push:
    branches: [main]
  pull_request:
    branches: [main]

jobs:
  test-and-build:
    runs-on: ubuntu-latest
    defaults:
      run:
        working-directory: app
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'
          cache: gradle
      - name: Test
        run: ./gradlew --no-daemon test
      - name: Build JAR
        run: ./gradlew --no-daemon bootJar
      - uses: actions/upload-artifact@v4
        with:
          name: shoplite-jar
          path: app/build/libs/*.jar
```

Đặt workflow đúng thư mục `.github/workflows/`. Push commit lên `main`, vào GitHub > Actions, mở lần chạy mới nhất và xem log bước lỗi. Mục tiêu mốc 1: workflow xanh.

## 6. Junior – chẩn đoán Compose production

Đọc cả `junior/docker-compose.yml`, `junior/nginx/default.conf`, `junior/.env.example`. Với mỗi lỗi, ghi lại hiện tượng và log trước khi sửa. Các điểm cần kiểm tra:

1. Nginx và app cùng map cổng máy `8080` sẽ xung đột; chỉ proxy nên publish `8080:80`.
2. Nginx proxy phải gọi cổng trong container của app là `8080`, không phải `8081`.
3. Trong network Compose, hostname DB là tên service `db`, không phải `localhost`.
4. Tên biến mật khẩu trong Compose phải khớp chính xác tên trong `.env.example` và tên app nhận (`DB_PASSWORD`).
5. App phải dùng cùng DB/user/password mà PostgreSQL được khởi tạo.
6. Thêm healthcheck cho DB (dùng `pg_isready`) và app (gọi `/actuator/health`); cấu hình app phụ thuộc DB với `condition: service_healthy`.
7. Thêm restart policy. Phần nâng cao: chỉ proxy có `ports`, đặt giới hạn bộ nhớ app.

Compose thường dùng `env_file` để đưa biến vào container và `${VAR}` để nội suy cấu hình từ `.env`. Lệnh có `-f junior/docker-compose.yml` vẫn lấy `.env` mặc định từ thư mục làm việc hiện tại; chạy từ repo root như đề yêu cầu và xác nhận bằng `docker compose -f junior/docker-compose.yml config`.

Chạy từ root:

```sh
cp junior/.env.example junior/.env
docker compose -f junior/docker-compose.yml config
docker compose -f junior/docker-compose.yml up -d --build
docker compose -f junior/docker-compose.yml ps
docker compose -f junior/docker-compose.yml logs --tail=100 db app proxy
curl -i http://localhost:8080/api/products
curl -i http://localhost:8080/actuator/health
```

Cả `db` và `app` cần hiện healthy. Nếu không, xem log từng service; không chỉ restart lặp lại mà chưa xác định nguyên nhân. Dừng stack bằng:

```sh
docker compose -f junior/docker-compose.yml down
```

## 7. Pipeline phát hành GHCR (`release.yml`)

Đề mẫu đã có workflow nhưng cần rà soát các cấu hình sau:

- Java phải là 17 và chạy Gradle đúng thư mục `app` (`./gradlew test`).
- Build image dùng context `./app` vì Dockerfile nằm ở `app/Dockerfile`.
- Đăng nhập `ghcr.io` bằng `GITHUB_TOKEN` và đặt `permissions: contents: read, packages: write`; không dựa vào secret token không tồn tại.
- Tag image lấy từ `${{ github.ref_name }}`; tên phải là `ghcr.io/<owner>/shoplite:<tag>`.
- Tag `release-*` phải gắn trên commit đã push của `main`, rồi push tag để kích hoạt workflow.
- Bản nâng cao: chạy test trước khi publish, đẩy cả tag release và `latest`; truyền `APP_VERSION` lúc build nếu cần `/api/version` trả đúng tag.

Sau khi push tag, xem Actions. Khi workflow xanh, vào Packages để kiểm tra image và quyền public; thử pull/run image theo lệnh trong đề. Với lỗi permission, kiểm tra package permissions và thiết lập Actions; với lỗi build, mở log build cụ thể.

## 8. Ghi `bai_lam.md` và hoàn tất

- Điền họ tên, mã sinh viên, lớp và URL repository.
- Đánh dấu checkbox chỉ khi phần đó đã hoàn thành và push.
- Pha 2: mỗi sự cố có hiện tượng/log, nguyên nhân, cách sửa, lệnh chứng minh.
- Nhật ký AI phải phản ánh thật: câu hỏi đã hỏi, gợi ý nhận được, điều bạn giữ/sửa/bỏ và lý do.
- Trước từng mốc, xác nhận branch `main` đã push, tag cần thiết đã push và Actions đã chạy.

```sh
git status
git log --oneline --graph --decorate -12
git push origin main
```

## 9. Quy trình tìm lỗi nhanh

1. Đọc lỗi đầu tiên trong log: `docker compose ... logs <service>` hoặc trang Actions.
2. Kiểm tra cấu hình Compose sau nội suy: `docker compose ... config`.
3. Kiểm tra container, port, mount, restart: `docker ps -a`, `docker inspect <name>`.
4. Kiểm tra kết nối qua endpoint bằng `curl -i`.
5. Sửa một nhóm nguyên nhân, chạy lại đúng lệnh kiểm chứng, ghi kết quả.
6. Commit thay đổi, push, kiểm tra trạng thái remote/Actions.


